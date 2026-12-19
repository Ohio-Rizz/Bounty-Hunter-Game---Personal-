[Evidence directory](../DIRECTORY.md) / R04

# Keep options between sessions

```mermaid
flowchart TD
    N0["Change options"]
    N1["Save dirty settings"]
    N0 --> N1
    N2["Relaunch"]
    N1 --> N2
    N3["Restore saved preferences"]
    N2 --> N3
```

## From player action to game state

1. [OptionsPanel · L97](../../Source/GameMenu/OptionsPanel.cs#L97) — The options panel calls SaveIfDirty to avoid unnecessary writes.
2. [GameSettings · L268](../../Source/GameMenu/GameSettings.cs#L268) — Save serializes the current preferences to settings.json separately from gameplay progress.
3. [GameRuntime · L37](../../Source/GameMenu/GameRuntime.cs#L37) — Initialization loads settings.
4. [GameSettings · L246](../../Source/GameMenu/GameSettings.cs#L246) — Load reads JSON, creates defaults if no valid settings are available and sanitizes values.
5. [GameSettings · L436](../../Source/GameMenu/GameSettings.cs#L436) — ApplyAudio maps preferences to audio output.

## Reproduce on Windows

Change master volume to a distinctive value. Close Options, quit normally, relaunch and compare the slider. Restore the original value afterward.

*The links show recovered code from the packaged build. This is a manual check with expected results. No gameplay capture or completed playtest is claimed.*
