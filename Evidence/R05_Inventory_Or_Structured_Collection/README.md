[Evidence directory](../DIRECTORY.md) / R05

# Pick up items with limited space

```mermaid
flowchart TD
    N0["Pick up stack"]
    N1["Check equipment and matching stacks"]
    N0 --> N1
    N2["Try empty slots"]
    N1 --> N2
    N3["Show amount collected or inventory warning"]
    N2 --> N3
```

## From player action to game state

1. [PlayerInventory · L201](../../Source/GameHUD/PlayerInventory.cs#L201) — TryAdd first attempts to equip a backpack or a trinket that is not already equipped.
2. [ItemContainer · L111](../../Source/GameHUD/ItemContainer.cs#L111) — Merge combines compatible stacks. A partial merge can leave units outstanding.
3. [PlayerInventory · L225](../../Source/GameHUD/PlayerInventory.cs#L225) — Preferred items get a hotbar attempt. Remaining items try main storage, backpack contents and finally the hotbar.
4. [ItemPickup · L94](../../Source/GameHUD/ItemPickup.cs#L94) — Full success removes the world object. Partial success updates its remaining count. No transfer shows Inventory full.

## Reproduce on Windows

With every slot occupied, leave room for two more units in one stack. Pick up five matching units. Expect two to merge and three to remain in the world. Free a slot and collect the rest.

*The links show recovered code from the packaged build. This is a manual check with expected results. No gameplay capture or completed playtest is claimed.*
