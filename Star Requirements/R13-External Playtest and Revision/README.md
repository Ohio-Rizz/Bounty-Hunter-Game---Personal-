[Bounty Hunter](../../README.md) / [Star requirements](../DIRECTORY.md) / R13

# External Playtest and Revision

**75 possible points** · [Project contract](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R13-External%20Playtest%20and%20Revision/image.webp) · [Windows build](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/tag/windows-1)

Collect consented external feedback, connect each issue to a revision and retest the same behavior.

## How it works

```mermaid
flowchart LR
 A[Obtain consent] --> B[Record observation]
 B --> C[Reproduce issue]
 C --> D[Link fix]
 D --> E[Repeat scenario]
 E --> F[Record result]
```

[Original tester notes](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R13-External%20Playtest%20and%20Revision/Read.md) contain two responses. The contract asks for at least three. The checks below are proposed retests.

| Observation | Retest on the original and revised builds |
|---|---|
| Tester 1 found missions repetitive and bosses easy at low level. | Use the same hunter and loadout. Record objectives, encounter length and damage taken on two early jobs. |
| Tester 2 could outrun the tutorial narration. | Advance quickly twice and record which instructions finish before the next prompt. |
| Tester 2 reported an obscured bottom row on the elevator. | Use the same resolution and approach angle. Capture the panel and select each bottom-row destination. |
| Tester 2 reported slippery steering. | Drive the same vehicle through the same turn at a matched speed. Compare drift and stopping distance. |

The existing image is the contract sheet. It does not show the elevator.

## Verification

**Two responses found. Consent, third tester, fixes and retests unverified.**

Document consent for each participant, collect a third independent response and link each implemented fix to its commit. Record the before and after build IDs, steps, actual result and tester verdict. Keep unresolved reports open.

[Return to the evidence map](../DIRECTORY.md)
