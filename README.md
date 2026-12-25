# Boundary

A live cricket streaming app built with Expo and React Native, and monitored with [Measure](https://measure.sh).

Boundary shows a simulated T20 final with live video, a score overlay, ball-by-ball commentary, scorecards and a win-probability chart. It's a demo of a problem that crash reports miss: the video freezes in the last overs while the app keeps running. The repo has the version that freezes, the fix, and a mock server to reproduce both.

![Boundary: home, commentary, scorecard and win chance screens](docs/images/app-tour.png)

*Captured in the web build, where the video area is blank. On Android, the video plays:*

<img src="docs/images/watch-and-account.png" alt="The Watch and Account screens on a Pixel 2 emulator" width="560">

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [The freeze and the fix](#the-freeze-and-the-fix)
- [Monitoring with Measure](#monitoring-with-measure)
- [Mock server](#mock-server)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Known limitations](#known-limitations)

## Features

- **Home:** the live match and upcoming fixtures
- **Watch:** live HLS video with a score overlay, commentary, scorecards and win chance
- **Schedule:** upcoming matches
- **Account:** settings, problem reports, and the app version

**Built with:** Expo SDK 58, React Native 0.88, Expo Router, `expo-video`, `@measuresh/react-native` and a Node.js mock server.

## Getting started

### Requirements

- Node.js 20 or later
- [ffmpeg](https://ffmpeg.org), to generate the demo video
- Android Studio, or Xcode for iOS

Boundary uses native modules, so it needs a development build and doesn't run in Expo Go.

### 1. Install

```bash
git clone https://github.com/kathankraithatha/Boundary.git
cd Boundary
npm install
```

### 2. Start the mock server

```bash
bash server/make-stream.sh   # once, to generate the video
npm run server
```

On Windows, run these in Git Bash.

### 3. Add your Measure keys (optional)

```bash
cp .env.example .env.local
```

Create one Measure app per platform and put the keys in `.env.local`. Without a key the app still runs, but Measure doesn't start.

The keys are written into the native projects when they're generated. If you change them after the first build, run `npx expo prebuild --clean` and build again.

### 4. Run the app

In a second terminal:

```bash
npm run android   # or: npm run ios
```

The Android emulator finds the server by itself. On a real phone, set `EXPO_PUBLIC_BOUNDARY_API` in `.env.local` to your computer's address on the local network, for example `http://192.168.1.20:8790`.

## The freeze and the fix

**The problem.** Version 1.0.0 downloaded the whole match every second to update the score. When the network got busy, new requests started before the old ones finished and took bandwidth from the video. The player fell too far behind the live stream and stopped for good, while the score kept updating.

<img src="docs/images/video-freeze.png" alt="Version 1.0.0 at over 19.0 and over 19.4: the score changes, but the video frame is the same" width="560">

**The fix.** The app loads the full match once, then asks only for new balls. It waits for each request to finish before planning the next one, and the server sets the pace. See [`scorePoller.ts`](src/live/scorePoller.ts) and [`liveScoreFeed.ts`](src/live/liveScoreFeed.ts).

**The result.** One run of each version, about two minutes long, on a Pixel 2 emulator with the traffic spike on:

| | 1.0.0 | Fixed |
| --- | --- | --- |
| Video | Stopped after 85 s | Played for the whole run |
| Rebuffers | 4 (6.3 s in total) | 0 |
| Player errors | 1 | 0 |
| Score requests | 114 | 35 |
| Score data | 8,983 KB | 87 KB |
| JavaScript stalls (100 ms or more) | 111 | 5 |

### Reproduce it

Start the server with the spike always on:

```bash
SPIKE=always npm run server
```

`main` has the fix. To see the freeze, check out version 1.0.0, build it, open **Watch live** and give it about two minutes:

```bash
git checkout 5c1a889
npm install
npm run android
```

To compare the two ways of polling without a phone, keep the server running and use the network simulator on `main`:

```bash
npm run demo:network
```

## Monitoring with Measure

Measure collects HTTP requests, crashes, network changes, CPU and memory by itself. Boundary adds what it knows about playback:

| Name | Type | What it records |
| --- | --- | --- |
| `watch.session` | Span | One viewing of a match |
| `match.load` | Span | Loading the match |
| `playback.startup` | Span | Time to the first video frame |
| `playback.rebuffer` | Span | Each pause, with the over, match phase and score requests in flight |
| `js.stall` | Span | JavaScript thread blocked for 250 ms or more |
| `stream_health` | Event | Rebuffers, stalls and score traffic, every 30 seconds |
| `watch_started`, `watch_ended` | Event | Start and end of a viewing |
| `player error: …` | Handled error | The player gave up |

The screenshots below are from an Android 14 emulator running 1.0.0.

**A rebuffer.** The video paused for 2.8 seconds with four score requests in flight. That number pointed to the cause.

![A playback.rebuffer trace in Measure with score_requests_in_flight set to 4](docs/images/measure-rebuffer-trace.png)

**The session timeline.** A single score request took 3.1 seconds, and the app sent a new one every second.

![A Measure session timeline with a slow request for the whole match](docs/images/measure-session-timeline.png)

**The player error.** The app didn't crash, so it reports the failure itself.

![The handled player error in Measure](docs/images/measure-player-error.png)

## Mock server

[`boundary_server.mjs`](server/boundary_server.mjs) replays the final from the 17th over, one ball every 8 seconds. By default, a traffic spike starts in the 18th over: the full score API slows down, and the video and score share a slower connection.

Change its behaviour with environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8790` | Server port |
| `SPIKE` | `auto` | Traffic spike: `auto`, `always` or `never` |
| `SPIKE_FROM_OVER` | `17` | Completed overs before the `auto` spike starts |
| `START_OVER` | `16` | Completed overs when the replay starts |
| `BALL_SECONDS` | `8` | Seconds between balls |
| `NORMAL_KBPS` | `8000` | Bandwidth per viewer |
| `SPIKE_KBPS` | `1600` | Bandwidth per viewer during the spike |
| `LOG_VIDEO` | off | Set to `1` to log video requests |

## Project structure

```text
src/
  app/          Screens (Expo Router)
  api/          API client and types
  components/   Score overlay, commentary, scorecard and chart
  live/         Score polling and match state
  telemetry/    Measure setup, playback and stall monitoring
server/         Mock API, match simulation and video generator
tools/          Network simulator
test/           Measure mock for the unit tests
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run android` / `npm run ios` | Build and run the app |
| `npm run server` | Start the mock server |
| `npm run demo:network` | Compare both polling methods without a phone |
| `npm test` | Run the unit tests |
| `npm run typecheck` | Check the types |

## Known limitations

- **The video doesn't restart after a player error.** With the fix in place, a network drop of about 20 seconds still left the video frozen after the connection came back.
- **`stream_health` doesn't count a dead player as a rebuffer.** After a player error it reports zero rebuffers, so check player errors as well.
- **The two switches on the Account screen are placeholders.** Alerts and Data saver don't change anything yet, and the stream has a single 480p quality.
- **The match, teams and network conditions are simulated.** Real phones and networks will give different numbers.
