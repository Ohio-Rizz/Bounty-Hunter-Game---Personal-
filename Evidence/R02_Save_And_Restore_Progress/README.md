[Evidence directory](../DIRECTORY.md) / R02

# Save and restore progress

```mermaid
flowchart TD
    N0["Pause and save"]
    N1["Capture player and world"]
    N0 --> N1
    N2["Write savegame.json"]
    N1 --> N2
    N3["Continue"]
    N2 --> N3
    N4["Restore progression and position"]
    N3 --> N4
```

## From player action to game state

1. [PauseMenu · L312](../../Source/GameMenu/PauseMenu.cs#L312) — SaveGame flashes GAME SAVED on success and plays a denial sound on failure.
2. [GameFlow · L148](../../Source/GameMenu/GameFlow.cs#L148) — Save rejects calls outside gameplay. It captures the player, adds play time and publishes the Saved event only after a successful write.
3. [SaveSystem · L213](../../Source/GameMenu/SaveSystem.cs#L213) — The snapshot includes progression, cars, districts, contacts and story.
4. [SaveSystem · L106](../../Source/GameMenu/SaveSystem.cs#L106) — Write stages JSON in a temporary file before replacing the save.
5. [GameRuntime · L140](../../Source/GameMenu/GameRuntime.cs#L140) — The runtime calls RestoreImmediate after loading.
6. [SaveSystem · L265](../../Source/GameMenu/SaveSystem.cs#L265) — RestoreImmediate sends saved data back to the progression, district, contacts and story systems.
7. [GameRuntime · L181](../../Source/GameMenu/GameRuntime.cs#L181) — The runtime restores position separately.

## Reproduce on Windows

Stand at a recognizable landmark and note your level. Save from Pause and wait for GAME SAVED. Move away, then reload without another save or autosave. Compare the landmark and level.

*The links show recovered code from the packaged build. This is a manual check with expected results. No gameplay capture or completed playtest is claimed.*
