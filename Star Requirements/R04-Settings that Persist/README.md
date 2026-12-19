[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R04

# Settings that Persist

**50 possible points** · [Project contract](../Contract.md) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

Keep display and audio preferences separate from mission progress.

## How it works

```mermaid
flowchart LR
 A[Edit options] --> B{Dirty?}
 B -->|No| C[Skip write]
 B -->|Yes| D[Save settings.json]
 D --> E[Reload and sanitize]
 E --> F[Apply preferences]
```

[OptionsPanel L97](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/OptionsPanel.cs#L97) requests SaveIfDirty. [GameSettings L290](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameSettings.cs#L290) only writes changed preferences. [GameSettings L246](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameSettings.cs#L246) loads settings.json or creates defaults on a failed read. [GameSettings L298](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameSettings.cs#L298) clamps field of view to 50–120 and master volume to 0–100. [GameSettings L436](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameSettings.cs#L436) divides master volume by 100 unless focus muting applies.

## Verification

[Executed checks](../R10-Automated%20Regression%20Tests/Tests/Restart.cs) · [Run log](../R10-Automated%20Regression%20Tests/Tests/normal.txt)

The harness writes isolated JSON files and starts a new process. It exercises the game’s story methods and settings fields independently of Unity’s file handling.

**Settings fields round-trip in test JSON. In-game validation and restart pending.**

Set master volume to 37 and field of view to 80. Close Options and restart without saving progress. Check both values. On a backed-up test profile, try 140 for volume and 30 for field of view in settings.json. Expect 100 and 50 after reload. Restore the backup.

[Return to the evidence map](../DIRECTORY.md)
