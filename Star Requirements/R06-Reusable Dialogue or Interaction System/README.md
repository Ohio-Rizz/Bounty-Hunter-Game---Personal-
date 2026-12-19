[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R06

# Reusable Dialogue or Interaction System

**50 possible points** · [Project contract](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R06-Reusable%20Dialogue%20or%20Interaction%20System/image.webp) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

The doctor and police desk supply different choices to the same dialogue panel.

## How it works

```mermaid
flowchart TD
 A[Doctor] --> C[Build option list]
 B[Police officer] --> C
 C --> D{Disabled reason present?}
 D -->|Yes| E[Show reason]
 D -->|No| F[Invoke callback]
 F --> G[Refresh available options]
```

[DialogOption L13](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/DialogOption.cs#L13) holds text, an action and an optional disabled reason. [NpcDialog L92](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/NpcDialog.cs#L92) requests options from the NPC. [NpcDialog L192](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/NpcDialog.cs#L192) shows the reason instead of invoking a disabled action.

- [HospitalDoctor L35](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/HospitalDoctor.cs#L35) offers a heal only when elapsed time exceeds 300 seconds. A living patient receives a heal request for 35% of maximum health.
- [PoliceOfficer L199](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/PoliceOfficer.cs#L199) generates choices from available contracts. [PoliceOfficer L270](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Districts/PoliceOfficer.cs#L270) submits proof and rebuilds the list.

[Two sample content rows](../R10-Automated%20Regression%20Tests/Tests/options.json) demonstrate an extension in the test harness. Add a label and reply pair, then rerun R10. The game constructs options in C# and does not load this sample JSON.

## Verification

**Two option callbacks passed. Live NPC interactions pending.**

Request a second immediate heal and check the denial message. Compare police options before and after booking a target. [The callback test](../R10-Automated%20Regression%20Tests/Tests/Program.cs#L42) exercises the real option class outside the scene.

[Return to the evidence map](../DIRECTORY.md)
