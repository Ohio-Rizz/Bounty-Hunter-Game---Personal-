[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R02

# Save and Restore Progress

**50 possible points** · [Project contract](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R02-Save%20and%20Restore%20Progress/image.webp) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

Keep meaningful progress across sessions and handle invalid files.

## How it works

```mermaid
flowchart TD
 A[Pause and save] --> B[Capture player and story]
 B --> C{Write succeeds?}
 C -->|No| D[Deny save]
 C -->|Yes| E[Show GAME SAVED]
 E --> F[Restart and read save]
 F --> G{Valid header?}
 G -->|No| H[Disable Continue]
 G -->|Yes| I[Restore state then position]
```

The pause menu calls SaveGame at [PauseMenu L312](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/PauseMenu.cs#L312). [GameFlow L148](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameFlow.cs#L148) rejects saves outside gameplay. [SaveSystem L106](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/SaveSystem.cs#L106) writes a temporary JSON file before moving or replacing the destination. A failed write returns false.

[SaveSystem L56](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/SaveSystem.cs#L56) rejects a missing record or nonpositive version. [SaveSystem L265](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/SaveSystem.cs#L265) restores progression, districts, contacts and story. [GameRuntime L174](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameMenu/GameRuntime.cs#L174) waits a frame before restoring position, session and vehicles.

## Verification

**In-memory restoration passed. Disk and restart checks pending.**

[R10 results](../R10-Automated%20Regression%20Tests/Tests/normal.txt) cover story snapshots. On a disposable profile, save at a landmark, close and reopen, then compare location, mission and inventory. With the game closed, back up savegame.json and test a copy containing `{"version":0}`. Continue should be unavailable. Restore the backup before playing.

[Return to the evidence map](../DIRECTORY.md)
