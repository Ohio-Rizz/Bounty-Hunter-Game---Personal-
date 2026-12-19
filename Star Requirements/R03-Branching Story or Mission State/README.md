[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R03

# Branching Story or Mission State

**75 possible points** · [Project contract](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R03-Branching%20Story%20or%20Mission%20State/image.webp) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

The rooftop choice produces two different playable outcomes even though both reach the Epilogue. **Ending spoilers follow.**

## How it works

```mermaid
flowchart TD
 A[Rooftop choice] --> B{Choice equals spare?}
 B -->|Yes| C[Record spared and previous hunter]
 B -->|No| D[Record ended and award XP]
 C --> E[Reset progression and request daughter character]
 D --> F[Deposit if account exists]
 E --> G[Epilogue]
 F --> G
 G --> H[Save and reload ending]
```

[StoryFinale L31](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryFinale.cs#L31) routes the choice. The paths differ in both identity and progression.

| Path | State change | Player-facing outcome |
|---|---|---|
| [StoryFinale L57](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryFinale.cs#L57) End | Sets `ended`, awards 4,000 XP and deposits 25,000 if an account exists. | The hunter receives the “her” chip and THE STORY GOES ON message. |
| [StoryFinale L79](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryFinale.cs#L79) Spare | Sets `spared`, remembers the previous character and resets the level to 1, XP and skill points to 0. | Switches to the daughter if the actor and definition exist. Missing assets leave the father active despite the saved flag. |

[StoryState L33](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryState.cs#L33) derives PlaysDaughter from the ending. [StoryState L97](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryState.cs#L97) captures it and [StoryState L149](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Story/StoryState.cs#L149) restores it.

## Verification

**Both ending values round-trip. Cinematics and rewards pending.**

[Executed checks](../R10-Automated%20Regression%20Tests/Tests/Program.cs#L18) set each ending, capture it, clear live state and reload. They test persistence after the choice. To exercise the choice itself, use two copies of a pre-finale save. Compare the actor, chip, balance and level immediately afterward and after Continue.

[Return to the evidence map](../DIRECTORY.md)
