[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R13

# External Playtest and Revision

**75 possible points** · [Project contract](../Contract.md) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

## Three playtest responses

The team supplied three sets of answers to the same six questions. A team member confirmed that all three testers agreed to be named alongside their feedback. The third response did not include a name.

| Tester | What worked | What to improve |
|---|---|---|
| Cody | Found the game fun and easy to understand. Controls were straightforward. | Missions felt repetitive and bosses felt too easy even at low levels. |
| Del | Liked balancing debt, story missions and bounties. Praised towing, the automatic return to the driver’s seat and the settings menu. | Fast movement cut off tutorial lines. An object obscured the elevator’s bottom row. Cars felt slippery. |
| Tester 3 | Enjoyed the game, understood the controls and reported no confusion or glitches during the session. | Suggested changing some sound effects without identifying specific cues. |

## Team revision · Van placement

A van intersected a wall in one level. The team adjusted its X, Y and Z coordinates and reported that the van cleared the wall afterward.

**Related code.** [StoryArenas.Car](../../Source/Story/StoryArenas.cs#L330-L344) accepts a three-dimensional position separately from the vehicle rotation and model. [The courier van](../../Source/Story/StoryArenas.cs#L894) illustrates a placement call. Multiple vans appear in the game, so this example does not identify the specific edit.

The team reported this result separately from the three responses above. The exact coordinates before and after the change are unavailable.

**Retest result — passed.** A team member reported that both they and an external tester saw the corrected placement in the level. The van no longer intersected the wall.

## Revision experiment · Tutorial narration

[Original method](../../Source/Story/Tutorial.cs#L667-L686) · [Queue prototype](Narration/Queued.cs) · [Test program](Narration/Program.cs) · [Results](Narration/results.txt)

Del could advance faster than the narrator. When a new prompt arrives, the recovered Narrate method calls Stop on unfinished speech before starting the next line. The test reproduces that behavior with a simulated audio player.

| Case | Result |
|---|---|
| Original method receives Move then Interact before Move finishes | One interrupted line |
| Prototype receives Move, Interact and Inventory in quick succession | Only Move starts immediately |
| Each simulated line completes | All three start in order with zero interruptions |
| Player skips with Drive waiting | Current line stops and Drive never starts |

Run `dotnet run` from the Narration folder with .NET 8. These four checks are separate from the R10 suite. The prototype leaves the Windows release unchanged. In a Unity integration, advance the queue only on [active frames](../../Source/Story/Tutorial.cs#L752-L765) and clear it on [skip](../../Source/Story/Tutorial.cs#L868-L880). A player retest should check whether delayed instructions still arrive in time to be useful.

## Other code review targets

| Feedback | Relevant code | Open question |
|---|---|---|
| Mission variety and difficulty | [Mission list](../../Source/Story/StoryMissionList.cs#L35) and [boss health](../../Source/Bounties/CombatCurve.cs#L35) | Which objectives repeat and how quickly do low-level hunters win? |
| Elevator visibility | [Button and stop mapping](../../Source/CyberpunkCity/CityElevatorButton.cs#L19) | Which scene object blocks the lowest row? |
| Slippery handling | [Tire grip](../../Source/CyberpunkCity/CityCarPhysics.cs#L546) | Does the same turn feel more controllable after tuning? |
| Sound effects | [HUD playback](../../Source/GameHUD/HUDAudio.cs#L175) | Which specific sound should change? HUD audio is one possible starting point. |

**Evidence limits.** The responses document feedback. The reported retest covers the van placement only. The narration queue remains a prototype.

[Return to the evidence map](../DIRECTORY.md)
