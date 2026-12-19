[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R10

# Automated Regression Tests

**75 possible points** · [Project contract](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R10-Automated%20Regression%20Tests/image.webp) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

Run regression checks against the compiled Windows game assembly without launching Unity.

## How it works

```mermaid
flowchart TD
 A[Check assembly hash] --> B[Capture both endings]
 B --> C{Inject loss of spared ending?}
 C -->|No| D[Restore unchanged data]
 C -->|Yes| E[Clear saved ending]
 D --> F[Compare restored state]
 E --> F
 F --> G[Check boundaries and callbacks]
 G --> H[Return nonzero on failure]
```

[Test source](Tests/Program.cs) · [Project](Tests/Tests.csproj) · [Normal log](Tests/normal.txt) · [Injected failure log](Tests/injected.txt)

| Case | Input | Assertion |
|---|---|---|
| Normal | Two endings at Epilogue | Reload preserves ending, identity flag, stage, memory and story flag. |
| Boundary | Negative counters, duplicate and empty memories | Counters stop at zero. Exactly one valid memory remains. |
| Invalid | Null ending or version zero | No stale daughter state survives. |
| Interaction | Two [sample options](Tests/options.json) | Each callback produces the corresponding reply. |
| Known fault | Clear the spared ending between capture and load | The spared branch assertion fails. |

The injected fault simulates a lost field in memory. It does not modify a player save or establish a defect in the released game.

## Verification

**12/12 passed. The injected failure produced 11/12 and exit code 1.**

Install the .NET 8 SDK and extract the linked game ZIP. Open PowerShell in this folder’s Tests directory. Set the first line to the actual extracted path.

```powershell
$managed = (Resolve-Path 'C:\Games\games\My project_Data\Managed').Path
dotnet build "-p:Managed=$managed"
dotnet bin/Debug/net8.0/Tests.dll
dotnet bin/Debug/net8.0/Tests.dll --inject
```

The ordinary run must exit 0. The final command should exit 1 with **FAIL spared restores branch**. The harness calls [StoryState L97](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryState.cs#L97) and [StoryState L117](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryState.cs#L117) directly. Unity visuals, disk I/O and the cinematic are outside the harness.

[Return to the evidence map](../DIRECTORY.md)
