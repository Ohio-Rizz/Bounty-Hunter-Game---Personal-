# Bounty Hunter

Choose a hunter in Helix City, take HSC contracts and deliver wanted targets to the police desk. Bank the reward and spend skill points as you level up.

**[Windows release](https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/releases/latest)** · **[Star requirements](Star%20Requirements/DIRECTORY.md)** · [Gameplay guides](Evidence/DIRECTORY.md) · [Recovered C#](Source/) · [Build details](Project/)

## Start playing

Extract **Bounty-Hunter-Windows.zip** completely. Open **games** and run **My project.exe** alongside its data folder. Use the mouse or arrow keys to select, Enter to confirm and Esc to go back. Choose **Continue** to keep a saved hunter. Starting a new run replaces prior progress.

## Star requirements

Select a requirement to see the game logic, linked C# and verification steps. The [test suite](Star%20Requirements/R10-Automated%20Regression%20Tests/) runs against the Windows game assembly. All 12 checks passed. Manual gameplay checks are listed separately.

| ID | Requirement | Possible points | Evidence status |
|---|---|---:|---|
| [R01](https://github.com/laluni5732-arch/Final-Repo/blob/bb6496c/Star%20Requirements/R01-Working%20Project%20Foundation/README.md) | Working Project Foundation | 150 | Build and code linked. Windows run and individual explanations pending. |
| [R02](Star%20Requirements/R02-Save%20and%20Restore%20Progress/README.md) | Save and Restore Progress | 50 | In-memory restoration passed. Disk and restart checks pending. |
| [R03](Star%20Requirements/R03-Branching%20Story%20or%20Mission%20State/README.md) | Branching Story or Mission State | 75 | Both ending values round-trip. Cinematics and rewards pending. |
| [R04](Star%20Requirements/R04-Settings%20that%20Persist/README.md) | Settings that Persist | 50 | Code traced. Restart and invalid-value checks pending. |
| [R05](Star%20Requirements/R05-Inventory%20or%20Structured%20Collection/README.md) | Inventory or Structured Collection | 75 | Code traced. Capacity and removal checks pending. |
| [R06](Star%20Requirements/R06-Reusable%20Dialogue%20or%20Interaction%20System/README.md) | Reusable Dialogue or Interaction System | 50 | Two option callbacks passed. Live NPC interactions pending. |
| [R09](Star%20Requirements/R09-Modular%20Architecture/README.md) | Modular Architecture | 75 | Dependency map and isolated extension tested. Production revision unverified. |
| [R10](Star%20Requirements/R10-Automated%20Regression%20Tests/README.md) | Automated Regression Tests | 75 | 12/12 passed. The injected failure produced 11/12 and exit code 1. |
| [R13](Star%20Requirements/R13-External%20Playtest%20and%20Revision/README.md) | External Playtest and Revision | 75 | Two responses found. Consent, third tester, fixes and retests unverified. |
| [R15](Star%20Requirements/R15-Three%20district%20levels%20or%20scenarios/README.md) | Three distinct levels or scenarios | 100 | Three walkthroughs mapped. End-to-end Windows checks pending. |

## Follow a contract through the code

[Accept a bounty](Evidence/R03_Mission_State/) → [manage inventory](Evidence/R05_Inventory_Or_Structured_Collection/) → [upgrade your hunter](Evidence/A01_Hunter_Progression/) → [save and resume](Evidence/R02_Save_And_Restore_Progress/).

The Windows ZIP contains the playable build. GitHub's automatic source archives contain the documentation and recovered scripts. See [release notes](Release/).
