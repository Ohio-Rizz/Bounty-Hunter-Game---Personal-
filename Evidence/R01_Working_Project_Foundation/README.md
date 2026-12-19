[Evidence directory](../DIRECTORY.md) / R01

# Choose a hunter or resume a save

```mermaid
flowchart TD
    N0["Open menu"]
    N1["Check save data"]
    N0 --> N1
    N2["Select New Game or Continue"]
    N1 --> N2
    N3["Load the city"]
    N2 --> N3
```

## From player action to game state

1. [MainMenuController · L166](../../Source/GameMenu/MainMenuController.cs#L166) — The menu reads the save header. Without a record it disables Continue and selects New Game.
2. [MainMenuController · L187](../../Source/GameMenu/MainMenuController.cs#L187) — Starting passes the selected hunter ID to GameFlow.
3. [GameFlow · L97](../../Source/GameMenu/GameFlow.cs#L97) — NewGame clears prior progress, sets the launch mode, resets the timer and loads the game scene.
4. [GameFlow · L106](../../Source/GameMenu/GameFlow.cs#L106) — Continue uses the saved scene when available and falls back to the configured game scene if that scene cannot load.

[Code coverage by requirement](../../Star%20Requirements/DIRECTORY.md) · [Executed checks](../../Star%20Requirements/R10-Automated%20Regression%20Tests/Tests/normal.txt)
