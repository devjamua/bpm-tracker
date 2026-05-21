# BPM Tracker — Minimalist BPM for iOS

A beautifully minimal BPM tracking app for musicians, DJs, and audiophiles.

## Setup in Xcode

1. Open **Xcode** → File → New → Project → **App** (iOS)
2. Product Name: `BPMTracker`
3. Interface: **SwiftUI**, Language: **Swift**
4. Replace the generated files with the files from this project's `BPMTracker/` folder
5. Ensure the `Info.plist` keys for microphone and motion are included
6. Build and run on a device (microphone + accelerometer require a real device)

## Architecture

```
BPMTracker/
├── App/
│   └── BPMTrackerApp.swift       # App entry point
├── Models/
│   ├── BPMEngine.swift           # Core BPM calculation (shared)
│   ├── AudioBPMDetector.swift    # Microphone-based auto-detection
│   ├── ShakeDetector.swift       # Accelerometer shake detection
│   └── TrackingMode.swift        # Mode enum (tap/shake/listen)
├── Views/
│   ├── ContentView.swift         # Root view & navigation
│   ├── BPMDisplayView.swift      # Large BPM number display
│   ├── PulseRingView.swift       # Animated pulse rings
│   ├── MainButton.swift          # Primary action button
│   └── ModeToast.swift           # Mode switch indicator
├── Theme/
│   └── ThemeManager.swift        # Adaptive dark/light colors
└── Assets.xcassets/              # Colors & app icon
```

## Features

- **Tap Mode** — Tap the button to the beat
- **Shake Mode** — Shake your phone rhythmically
- **Listen Mode** — Auto-detect BPM from ambient audio
- **Adaptive Theme** — Follows system dark/light mode
- **Haptic Feedback** — Subtle tactile responses
- **Pulse Animation** — Visual ring synced to detected BPM

## Requirements

- iOS 17.0+
- Xcode 15.0+
- Physical device recommended (microphone + accelerometer)
