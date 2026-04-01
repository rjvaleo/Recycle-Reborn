# Recycle Reborn

> Browser-based recreation of classic ReCycle audio processing software — processed entirely in your browser, zero install required.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-browser--native-00e5ff)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](https://github.com/rjvaleo/Recycle-Reborn)
[![No Build Step](https://img.shields.io/badge/build%20step-none-success)](https://github.com/rjvaleo/Recycle-Reborn)
[![Single File](https://img.shields.io/badge/delivery-single%20HTML%20file-blueviolet)](https://github.com/rjvaleo/Recycle-Reborn)
[![Last Commit](https://img.shields.io/github/last-commit/rjvaleo/Recycle-Reborn)](https://github.com/rjvaleo/Recycle-Reborn/commits/main)

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Functional Specification](#functional-specification)
  - [Audio Loading](#1-audio-loading)
  - [Silence Detection Engine](#2-silence-detection-engine)
  - [Waveform Visualization](#3-waveform-visualization)
  - [Audio Playback](#4-audio-playback)
  - [Loop Tail Synthesis](#5-loop-tail-synthesis)
  - [Export System](#6-export-system)
  - [Statistics Dashboard](#7-statistics-dashboard)
  - [User Interface](#8-user-interface)
- [Supported Formats](#supported-formats)
- [Browser Compatibility](#browser-compatibility)
- [Getting Started](#getting-started)
- [License](#license)

---

## Overview

**Recycle Reborn** is a fully self-contained, single-file web application that replicates the workflow of Propellerhead's classic ReCycle sampler tool. It ingests audio files, automatically detects individual sounds separated by silence, renders an interactive waveform, applies optional ReCycle-style ping-pong loop tails, and exports individual clips or batch ZIP archives — all entirely inside the browser with no server, no install, and no build pipeline.

---

## Tech Stack

| Layer            | Technology                                                                     |
| ---------------- | ------------------------------------------------------------------------------ |
| Markup           | HTML5 (semantic, single file)                                                  |
| Styling          | CSS3 (custom properties, CSS Grid, responsive)                                 |
| Logic            | Vanilla JavaScript (ES2020+)                                                   |
| Audio Engine     | Web Audio API (browser-native)                                                 |
| Canvas Rendering | Canvas 2D API (browser-native)                                                 |
| ZIP Packaging    | [JSZip v3.10.1](https://stuk.github.io/jszip/) (CDN, only external dependency) |
| Font             | IBM Plex Mono via Google Fonts CDN                                             |
| Hosting          | Any static file server or direct local `file://` open                          |
| Build System     | None                                                                           |
| Package Manager  | None                                                                           |

---

## Functional Specification

### 1. Audio Loading

**Purpose:** Accept audio files from the user and decode them into an in-memory audio buffer for processing.

**Inputs:**

- Drag-and-drop onto the drop zone
- Click-to-browse file picker

**Supported triggers:**

- `dragover`, `drop` events on the drop zone element
- `change` event on `<input type="file">`

**Processing pipeline:**

1. Detect file extension to select the appropriate decoder.
2. For `.aiff` / `.aifc`: run the **custom AIFF binary parser** (see §AIFF Parser) to handle Chrome's unreliable native AIFF decoding.
3. For all other formats (`.wav`, `.mp3`, `.flac`, `.ogg`): pass `ArrayBuffer` directly to `AudioContext.decodeAudioData()`.
4. On decode success: store `AudioBuffer` in global state, build the RMS cache, run initial segment detection, render waveform, populate stats and clip table.
5. On decode failure: display inline error message; retain prior state.

**Progress feedback:** A CSS animated progress bar is shown during file read and decoding phases.

---

### 2. Silence Detection Engine

**Purpose:** Find all non-silent regions in the decoded audio and return their start/end sample boundaries as segments.

**Algorithm:**

1. **RMS Frame Cache** — The audio buffer is divided into non-overlapping 512-sample frames. For each frame, the Root Mean Square (RMS) amplitude is computed across all channels mixed to mono. Values are stored in a `Float32Array` for O(1) lookup during re-detection.

2. **Threshold Conversion** — The user-supplied `top_db` value (decibels below full scale, 15–65 dB) is converted to a linear RMS threshold: `threshold = 10^(-top_db/20)`.

3. **Segment Extraction** — Frames with RMS ≥ threshold are marked "active". Contiguous active runs are collected into raw segment candidates `[startSample, endSample]`.

4. **Merging** — Overlapping or adjacent segments are merged into the minimum set of non-overlapping segments.

5. **Duration Filter** — Segments shorter than `minDuration` milliseconds (10–400 ms, configurable) are discarded.

6. **Boundary Padding** — Each surviving segment's start is pushed back and end is pushed forward by `pad` milliseconds (0–50 ms, configurable), clamped to the file boundaries.

**User-configurable parameters:**

| Parameter                    | Range     | Default | Effect                                          |
| ---------------------------- | --------- | ------- | ----------------------------------------------- |
| Silence threshold (`top_db`) | 15–65 dB  | 35 dB   | Higher = more sensitive, detects quieter sounds |
| Min clip duration (`mindur`) | 10–400 ms | 50 ms   | Higher = ignores short transients               |
| Boundary padding (`pad`)     | 0–50 ms   | 10 ms   | Adds pre/post silence buffer to each clip       |

**Output:** Array of `{ start, end }` objects in sample-domain, stored in global `segments[]`.

---

### 3. Waveform Visualization

**Purpose:** Render the full decoded audio waveform on an HTML Canvas element with overlaid segment markers, threshold guide, time scale, and playhead.

**Rendering layers (bottom to top):**

1. **Waveform fill** — Dark fill of the full normalized waveform amplitude across the canvas width.
2. **Waveform outline** — Cyan (`#00e5ff`) stroke over the waveform peak envelope.
3. **Segment regions** — Semi-transparent filled rectangles, each segment assigned a color from a 14-color rotation palette. Segment index numbers are drawn in matching colors above each region.
4. **Threshold guide** — Horizontal dashed white line at the amplitude corresponding to current `top_db`.
5. **Time axis** — Tick marks and MM:SS.sss labels at evenly spaced intervals.
6. **Playhead** — Animated white vertical line tracking current playback position.

**Interactivity:**

- Click anywhere on the canvas to start playback of the segment at that time position.
- Canvas re-renders on every parameter change (threshold, mindur, pad) and on every animation frame during playback.
- Pixel density is adjusted for high-DPI displays via `devicePixelRatio`.

---

### 4. Audio Playback

**Purpose:** Allow audition of individual segments or full clips using the Web Audio API.

**Behaviors:**

- Clicking a canvas region or the **Play** button in the clip table creates an `AudioBufferSourceNode` sliced to the segment's sample range.
- Only one clip plays at a time; starting a new clip stops the current one.
- A `requestAnimationFrame` loop updates the canvas playhead position and the time display in the waveform header during active playback.
- **Stop** buttons are available both in the waveform header and in each clip table row.
- When playback reaches the end of a clip, the playhead and state reset automatically.

---

### 5. Loop Tail Synthesis

**Purpose:** Generate a ReCycle-style ping-pong loop tail that extends each clip with a gradually decaying, forward/reverse bouncing repetition of its ending content.

**Algorithm:**

1. **Viability Check** — The requested tail length must be ≤ 28% of the clip's total duration and at least 10 ms absolute. If the request exceeds 28%, the tail is auto-clamped to the maximum viable length. If the clip is too short for any tail, the badge shows **TOO SHORT** and no tail is written.

2. **Source Extraction** — A segment of `tailSamples` samples is extracted from the end of the clip waveform to serve as the loop kernel.

3. **Ping-Pong Construction** — 2–8 cycles of alternating forward and reversed kernel copies are concatenated. The number of cycles is chosen to fill a reasonable duration.

4. **Amplitude Taper** — Each cycle's amplitude is multiplied by a decreasing factor so the tail decays naturally over time.

5. **Crossfade Join** — A cosine crossfade is applied at the boundary between the original clip content and the start of the ping-pong tail to eliminate clicks.

6. **Assembly** — The original clip samples followed by the synthesized tail samples are merged into a single output array for WAV encoding.

**User-configurable parameters:**

| Parameter           | Range     | Default |
| ------------------- | --------- | ------- |
| Tail length         | 20–200 ms | 80 ms   |
| Enable/disable tail | Toggle    | Off     |

**Tail viability badges** (shown per clip row):

| Badge       | Meaning                                   |
| ----------- | ----------------------------------------- |
| `OK`        | Tail applied at requested length          |
| `CLAMPED`   | Tail shortened to fit within 28% limit    |
| `TOO SHORT` | Clip too short for any tail; tail skipped |

---

### 6. Export System

**Purpose:** Encode audio segments as standard WAV files and deliver them to the user as individual downloads or a single batch ZIP archive.

**WAV Encoding:**

- Output format: 16-bit signed PCM, little-endian, mono or source channel count.
- WAV header is assembled manually (RIFF/WAVE/fmt /data chunks).
- If tail is enabled and viable, the synthesized tail samples are appended to the clip samples before encoding.
- Encoded `Blob` is delivered via a programmatically created `<a>` element with a `download` attribute.

**File naming:** `clip_001.wav`, `clip_002.wav`, … (zero-padded to 3 digits).

**ZIP Export:**

- All clips are encoded sequentially.
- Each encoded `ArrayBuffer` is added to a JSZip instance.
- The ZIP is generated asynchronously with `generateAsync({ type: 'blob' })`.
- `setTimeout` yields between encoding steps to keep the UI responsive.
- A progress counter (`Encoding N/M…`, `Zipping…`) is shown in the export bar during the operation.
- The final ZIP is downloaded as `recycle_reborn_clips.zip`.

---

### 7. Statistics Dashboard

**Purpose:** Provide a quick summary of the loaded file and detection results.

| Stat            | Description                                      |
| --------------- | ------------------------------------------------ |
| Source Duration | Total decoded audio length in seconds            |
| Clips Detected  | Number of segments surviving all filters         |
| Content Ratio   | Percentage of total duration covered by segments |
| Avg Clip Length | Mean segment duration in milliseconds            |

Statistics update automatically on every parameter change.

---

### 8. User Interface

**Layout:** Single-page, dark-themed (`#0a0a0f` background) CSS Grid layout.

**Sections (top to bottom):**

1. **Header** — Title, tagline, and horizontal nav/info bar.
2. **Drop Zone** — Drag-and-drop target with animated dashed border; collapses after a file is loaded.
3. **Progress Bar** — Full-width loading/encoding progress indicator.
4. **Controls Row** — Three labeled range sliders (top_db / mindur / pad) with live value readouts.
5. **Waveform Panel** — Canvas renderer, time display, playback stop button.
6. **Stats Grid** — 4-column card row.
7. **Clip Table** — Scrollable table with one row per segment.
8. **Export Bar** — ZIP download button, tail toggle, tail length slider.

**Responsive behavior:** Below 640 px viewport width, multi-column grids collapse to single-column stacks and font sizes reduce for readability on mobile devices.

**Color palette:**

| Variable       | Value             | Usage                              |
| -------------- | ----------------- | ---------------------------------- |
| `--accent`     | `#00e5ff`         | Primary highlight, waveform stroke |
| `--bg`         | `#0a0a0f`         | Page background                    |
| `--surface`    | `#13131a`         | Card / panel backgrounds           |
| `--border`     | `#1e1e2e`         | Dividers and outlines              |
| Segment colors | 14-color rotation | Waveform region overlays           |

---

## Supported Formats

| Format      | Decoder                                                       |
| ----------- | ------------------------------------------------------------- |
| WAV         | Browser `decodeAudioData`                                     |
| MP3         | Browser `decodeAudioData`                                     |
| FLAC        | Browser `decodeAudioData`                                     |
| OGG         | Browser `decodeAudioData`                                     |
| AIFF / AIFC | Custom binary parser (8/16/24/32-bit, `sowt`, `fl32`, `NONE`) |

> AIFF files are parsed with a custom JavaScript parser rather than the browser's native decoder because Chrome's `decodeAudioData` produces incorrect results with AIFF files, especially 24-bit ones. The parser reads the 80-bit IEEE 754 extended-precision sample rate field and handles all common AIFF compression types.

---

## Browser Compatibility

| Browser               | Status          |
| --------------------- | --------------- |
| Chrome / Chromium 90+ | Fully supported |
| Firefox 88+           | Fully supported |
| Safari 14.1+          | Fully supported |
| Edge (Chromium) 90+   | Fully supported |

Requires: Web Audio API, Canvas 2D API, Fetch API, ES2020 (`??`, `?.`, `Promise.all`).

---

## Getting Started

No server, no install, no build.

```sh
# Option 1 — open directly in a browser
open index.html

# Option 2 — serve locally with any static server
npx serve .
python3 -m http.server 8080
```

Then drop any supported audio file onto the page.

---

## License

MIT License — Copyright 2026 transelectronic.
See [LICENSE](./LICENSE) for full terms.
