# VoiceOS 0.1.25 Windows Hang Report

## Summary

VoiceOS 0.1.25 repeatedly becomes unresponsive on Windows during the onboarding `agent_mode_ask` step. Windows records application-hang events, while VoiceOS's own stall detector reports that the main event loop is blocked for approximately 21–26 seconds.

This report contains only sanitized findings. The original diagnostics are not public because they include local paths and Windows Error Reporting metadata.

## Environment

- VoiceOS: 0.1.25
- Operating system: Windows 11
- GPU configuration: NVIDIA discrete GPU plus Intel integrated graphics

## Steps to reproduce

1. Launch VoiceOS using a fresh profile.
2. Continue through onboarding until the agent voice prompt (`agent_mode_ask`).
3. Allow the onboarding narration to begin.
4. VoiceOS becomes unresponsive for roughly 23 seconds.
5. After audio playback finishes, the app processes a backlog of keyboard events.
6. The behavior repeats, and Windows records an application hang.

## Observed behavior

- Repeated Windows `AppHangTransient` and `AppHangB1` events for `VoiceOS.exe` 0.1.25.
- VoiceOS `stalls.log` records critical main-event-loop stalls lasting about 21–26 seconds.
- VoiceOS `main.log` shows onboarding voice playback starting immediately before the stall and completing immediately after it.
- Keyboard-listener events are delivered 8–18 seconds late afterward.
- Delayed input can cause agent activation and rollback churn.

## Troubleshooting controls

The problem was reproduced after each of the following independent tests:

- A completely fresh VoiceOS profile.
- Excluding VoiceOS from Windhawk and restarting the related service; no Windhawk module was loaded in VoiceOS.
- Launching VoiceOS with `--disable-gpu`.
- Running while CPU and memory usage were normal.

No correlated GPU-driver reset was found. VoiceOS's updater reported that version 0.1.25 was the latest available version at the time of testing.

## Expected behavior

Onboarding audio should play asynchronously without blocking the Electron main event loop. Keyboard input queued during audio playback should not be delivered many seconds late or trigger unintended agent activation.

## Likely area to investigate

The timestamps strongly suggest that onboarding audio playback is synchronously blocking the Electron main process, or that completion is being awaited on the main event loop. The audio duration and event-loop stall duration closely match.

## Diagnostics

A full diagnostic archive exists locally and can be provided privately to verified VoiceOS maintainers if required. It is intentionally not attached here because it contains Windows event data and potentially identifying local metadata.
