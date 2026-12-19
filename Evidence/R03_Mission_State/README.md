[Evidence directory](../DIRECTORY.md) / R03

# Accept a bounty and collect payment

```mermaid
flowchart TD
    N0["Choose HSC contract"]
    N1["Check eligibility"]
    N0 --> N1
    N2["Activate contract"]
    N1 --> N2
    N3["Present proof at station"]
    N2 --> N3
    N4["Deposit payout and mark Paid"]
    N3 --> N4
```

## From player action to game state

1. [HSCApp · L549](../../Source/Bounties/HSCApp.cs#L549) — The HSC interface calls Accept for the selected subject.
2. [BountyManager · L339](../../Source/Bounties/BountyManager.cs#L339) — CanAccept allows new and abandoned contracts. A paid job must be repeatable to reopen.
3. [BountyManager · L550](../../Source/Bounties/BountyManager.cs#L550) — Accept checks the account, current state, district access and level. A failed check returns a reason before activating the record.
4. [ContractState · L3](../../Source/Bounties/ContractState.cs#L3) — The record distinguishes None, Active, TargetDown, Paid and Abandoned.
5. [PoliceOfficer · L411](../../Source/Districts/PoliceOfficer.cs#L411) — The desk supplies the body and sets atStation to true.
6. [BountyManager · L688](../../Source/Bounties/BountyManager.cs#L688) — Only Active and TargetDown qualify. The game checks for a body at hand or consumes one proof item. A body left in the trunk can trigger a reminder.
7. [BountyManager · L708](../../Source/Bounties/BountyManager.cs#L708) — The bank receives the adjusted reward. The record changes to Paid and the claim count rises. Paid fails the open-contract check on a second submission.

## Reproduce on Windows

In solo play, compare a locked contract with an eligible one. Accept the eligible job, defeat the target and bring the body to the police desk. Record the bank balance before and after handover. A second attempt on the same closed contract should yield no additional deposit.

*The links show recovered code from the packaged build. This is a manual check with expected results. No gameplay capture or completed playtest is claimed.*
