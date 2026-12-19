[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R05

# Inventory or Structured Collection

**75 possible points** · [Project contract](../Contract.md) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

Follow a pickup from the ground to a slot, inspect its contents and remove units.

## How it works

```mermaid
flowchart TD
 A[Pickup] --> B[Try equipment and merges]
 B --> C{Units left?}
 C -->|No| D[Remove world pickup]
 C -->|Yes| E[Try free slots]
 E --> F{All stored?}
 F -->|Yes| D
 F -->|No| G[Keep remaining units and warn]
```

[PlayerInventory L201](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameHUD/PlayerInventory.cs#L201) routes eligible equipment first. [ItemContainer L111](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameHUD/ItemContainer.cs#L111) transfers the smaller of free stack space and remaining count. [ItemPickup L94](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameHUD/ItemPickup.cs#L94) removes a fully collected pickup or preserves the remainder.

[ItemTooltip L74](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameHUD/ItemTooltip.cs#L74) displays item metadata and count. [ItemContainer L168](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/GameHUD/ItemContainer.cs#L168) removes matching units from the last slot backward, clearing empty stacks. [BountyManager L695](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/d63c3554f05b1d44c9647633f69061de3ba4fb23/Source/Bounties/BountyManager.cs#L695) can consume one proof item at the desk when a body is unavailable.

## Verification

[Executed checks](../R10-Automated%20Regression%20Tests/Tests/Extra.cs) · [Run log](../R10-Automated%20Regression%20Tests/Tests/normal.txt)

The tests call the shipped assembly using managed test objects. They do not load Unity scenes or authored asset overrides.

**Five inventory checks passed, including overflow and empty removal.**

With one matching stack two units below capacity and no empty slots, take five. Expect two stored and three on the ground. Inspect the count, retry while full, then free a slot and collect the remainder. Submit one matching proof item without a body. Retry the closed claim and check that inventory and funds stay unchanged.

[Return to the evidence map](../DIRECTORY.md)
