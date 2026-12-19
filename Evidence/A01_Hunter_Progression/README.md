[Evidence directory](../DIRECTORY.md) / A01

# Earn and spend skill points

```mermaid
flowchart TD
    N0["Gain XP"]
    N1["Cross level threshold"]
    N0 --> N1
    N2["Earn skill point"]
    N1 --> N2
    N3["Check cost and level"]
    N2 --> N3
    N4["Increase skill rank"]
    N3 --> N4
```

## From player action to game state

1. [PlayerProgress · L132](../../Source/Progression/PlayerProgress.cs#L132) — AddXp ignores nonpositive awards. Below level 50 it repeatedly deducts each threshold and grants one point per level, carrying excess XP forward.
2. [SkillsWindow · L338](../../Source/Progression/SkillsWindow.cs#L338) — OnUpgrade requests a rank increase and displays the reason when it fails.
3. [PlayerProgress · L197](../../Source/Progression/PlayerProgress.cs#L197) — CheckUpgrade checks the rank cap, required level and available points in order.
4. [PlayerProgress · L219](../../Source/Progression/PlayerProgress.cs#L219) — Upgrade deducts the next rank cost, increments the rank and signals a change only after validation.

## Reproduce on Windows

Below level 50, cross one XP threshold. Compare points before and after. Buy an eligible rank and check the displayed cost against the deduction. Try a locked rank and verify that the balance stays unchanged.

*The links show recovered code from the packaged build. This is a manual check with expected results. No gameplay capture or completed playtest is claimed.*
