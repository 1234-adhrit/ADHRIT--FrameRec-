<p align="center">
  <img src="assets/framerec.png" alt="FrameRec app icon" width="128">
</p>

<h1 align="center">FrameRec</h1>
<p align="center">A lightweight Windows screen recorder built with Electron.</p>

**Website:** [FrameRec.onrender.com](https://adhrit-framerec.onrender.com/)

FrameRec records a display or a capturable app window, then saves the video directly to your PC. It can capture system sound, a microphone, and a movable webcam overlay. Recordings are saved automatically when you stop.

## Download FrameRec 1.0.0

- [Windows installer]([release/FrameRec-v1.0.0/FrameRec-1.0.0-Setup.exe])(https://github.com/1234-adhrit/ADHRIT--FrameRec-/releases/download/v1.0.0/FrameRec-1.0.0-Setup.exe)
- [Portable executable]([release/FrameRec-v1.0.0/FrameRec-1.0.0-Portable.exe])(https://github.com/1234-adhrit/ADHRIT--FrameRec-/releases/download/v1.0.0/FrameRec-1.0.0-Portable.exe) — run without installing

The installer offers a Start menu entry and desktop shortcut. FrameRec adds a tray icon when it launches and keeps running in the tray when its window is closed.

## Features

- **Display and app-window capture:** choose a connected display or an app window that Windows makes available for capture.
- **Automatic saving:** recordings go to the Windows Videos folder by default. Choose another directory in Settings; FrameRec saves each finished recording there without an extra save step.
- **Resolution, frame rate, and quality:** select Original, 1080p, 720p, or 480p; 15, 24, 30, or 60 FPS; and High, Balanced, or Low quality.
- **Encoder and format choices:** choose Auto, H.264, H.265/HEVC, VP8, VP9, or AV1 and MP4, WebM, MOV, or MKV. Options the current PC cannot use are disabled.
- **Smart Performance Detection:** enabled by default. It estimates a starting preset from logical CPU threads, installed RAM, and detected graphics hardware. It uses a conservative 30 FPS on the medium and high presets. Changing resolution, frame rate, or quality manually turns auto detection off; enable it again in Advanced settings to apply its recommendation.
- **Live recording stats:** see whole-PC CPU and RAM usage, FrameRec's RAM use, GPU usage when Windows exposes the counter, incoming capture FPS, and the amount of recording data captured so far. Hover the tray icon for a compact summary while FrameRec is minimized. Capture FPS measures incoming screen frames, not the game's own FPS.
- **Optional FPS watermark:** burn the measured capture FPS into the video. This uses a video compositor and adds some processing, so it is off by default.
- **Webcam overlay:** preview the default camera before recording. Drag the preview to move it or drag its lower-right handle to resize it; FrameRec remembers the layout. The camera remains active while Webcam overlay is enabled.
- **System sound and microphone:** system sound capture is enabled by default; microphone capture is optional.
- **Light and dark modes:** switch themes from the home screen; FrameRec remembers the choice.
- **Local recording:** FrameRec works offline and does not upload recordings.

### Smart Performance Detection presets

Smart detection uses the following starting points:

| Detected PC profile | Resolution | Frame rate | Quality |
| --- | --- | --- | --- |
| 8+ logical CPU threads, 16+ GB RAM, and a graphics adapter detected | 1080p | 30 FPS | Balanced |
| 4+ logical CPU threads and 8+ GB RAM | 720p | 30 FPS | Balanced |
| Below those profiles | 480p | 24 FPS | Low |

This is a hardware-based estimate. Game load and capture support vary, so you can change the settings yourself at any time.

## How to record

1. Open **Settings** and select a display or app window under **Record a display or app window**.
2. Choose where recordings should be saved. The default is the Windows Videos folder; use **Browse…** to select another location.
3. Adjust resolution, frame rate, encoder, format, and quality. Expand **Advanced settings** to apply the Smart Performance recommendation or enable the FPS watermark.
4. Turn on **System sound**, **Microphone**, or **Webcam overlay** as needed. When webcam is enabled, close Settings and arrange its preview on the home screen before recording.
5. Press **Start recording**. FrameRec gives a three-second countdown, then minimizes itself to the tray.
6. Press **Ctrl+Shift+R** or use the tray icon to stop. FrameRec automatically saves the recording and shows its file path.
7. To check live stats while recording, hover over the FrameRec tray icon. Restore FrameRec to see the full stats panel.

Recordings use a timestamped name such as `FrameRec Recording - 2026-12-13 19-30-00.mp4`.

## Build on Windows

Requirements: Windows x64, Node.js 22.12 or newer, and npm.

```powershell
npm install
npm run dist:win
```

The installer and portable executable are written to `release/FrameRec-v1.0.0`. For local development, run:

```powershell
npm start
```

## Notes

- Auto prefers H.264 for MP4, MOV, and MKV, and VP8 for WebM. Hardware encoder availability depends on the PC and its graphics drivers.
- GPU usage comes from Windows GPU engine performance counters. It can show as **Unavailable** when Windows or a graphics driver does not expose them.
- For smoother game capture, start with 720p at 30 FPS. Capturing a single app window can keep other desktop content out of the recording.
- The app is unsigned. Windows SmartScreen may show a first-run warning when installing or running it.

## License

FrameRec is distributed under the [MIT License](LICENSE).
