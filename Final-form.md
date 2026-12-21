# Bounty Hunter · Personal evidence notes

Use only claims you can explain and verify. The automated results describe recorded tests, including isolated checks with adapters. They do not establish personal authorship or a complete playthrough. Add your own story document to the foundation and branching entries.

## Working Project Foundation

**What actually works?**

I worked on the story and playtested the Windows build. The player can choose a hunter, take a bounty, fight the target and return proof for payment.

**Test input → expected → observed**

I equipped a gun and left-clicked → I expected the weapon to fire → I saw bullets leave the weapon when I clicked.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R01-Working%20Project%20Foundation/README.md

## Save and Restore Progress

**What actually works?**

Continue loads the hunter’s saved progress, including the current story stage and ending. The game checks the save version before using the data.

**Test input → expected → observed**

Automated test with a save adapter: save progress and reload in a new process → expect the same story state and rejection of an invalid version → the saved state returned and the version-zero file was rejected.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R02-Save%20and%20Restore%20Progress/README.md

## Branching Story or Mission State

**What actually works?**

My contribution was story work. The rooftop decision changes who the player controls after the ending. Spare switches to the daughter at level 1. End keeps the hunter and awards 4,000 XP. Both routes reach the epilogue.

**Test input → expected → observed**

Automated test: select Spare and End separately, then restore each saved branch → expect different outcomes to survive loading → Spare selected the daughter, End selected the other branch, and both ending flags restored correctly.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R03-Branching%20Story%20or%20Mission%20State/README.md

## Settings that Persist

**What actually works?**

Audio and display settings are stored separately from story progress, so a damaged game save does not erase the player’s preferences.

**Test input → expected → observed**

Automated test with adapters: save volume 37 and field of view 80, restart and corrupt the progress file → expect both preferences to survive → the test reloaded 37 and 80 and preserved them despite the invalid save.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R04-Settings%20that%20Persist/README.md

## External Playtest and Revision

**What actually works?**

Cody, Del and Cameron gave feedback on the game. In a separate placement fix, our team changed a van’s X, Y and Z coordinates because part of it went through a wall.

**Test input → expected → observed**

I checked the van in the affected level after the change → I expected the vehicle to clear the wall → an external tester and I both saw the van sitting clear of the wall.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R13-External%20Playtest%20and%20Revision/README.md

## Modular Architecture

**What actually works?**

The doctor and police officer decide which actions to offer. The shared dialogue panel displays those options and runs the selected action. The bounty manager handles proof and payment separately.

**Test input → expected → observed**

Automated component tests: give the shared panel two different questions → expect each to call its own response → the desk question and payment question each returned the matching reply. Separate warrant tests rejected a second claim.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R09-Modular%20Architecture/README.md

## Three distinct levels or scenarios

**What actually works?**

The hospital, HSC warrant and rooftop finale give the player three different objectives. Treatment depends on a cooldown, bounty payment requires proof, and the final decision determines the playable character.

**Test input → expected → observed**

Automated logic checks: retry treatment after 300 and 301 seconds, reclaim a closed warrant and choose Spare → expect treatment only after 300 seconds, no second payout and a character change → treatment passed at 301, the claim was rejected and Spare selected the daughter.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R15-Three%20district%20levels%20or%20scenarios/README.md

## Reusable Dialogue or Interaction System

**What actually works?**

The doctor and police desk use the same conversation panel. Each option carries an action or a reason it is unavailable. Closing the panel stops further selections.

**Test input → expected → observed**

Automated test: choose a disabled option, an enabled option and then try again while closing → expect zero, one and zero actions → the blocked choice showed a reason, the valid action ran once and the closing panel ignored input.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R06-Reusable%20Dialogue%20or%20Interaction%20System/README.md

## Automated Regression Tests

**What actually works?**

The regression suite checks the Windows game assembly and isolated C# logic. It can deliberately remove the saved Spare outcome to check whether the tests catch a broken ending.

**Test input → expected → observed**

Recorded runs: run normally, then inject a lost Spare ending → expect the clean run to pass and the altered run to flag the missing branch → 45 of 45 passed normally. The altered run failed the “spared restores branch” check.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R10-Automated%20Regression%20Tests/README.md

## Inventory or Structured Collection

**What actually works?**

Inventory slots combine matching items up to the stack limit. Extra items stay outside the full stack. Removing more than the slot contains only returns the available amount.

**Test input → expected → observed**

Automated test: add 5 items to a stack of 8 with a limit of 10, then request 12 twice → expect 3 left over and removals of 10 then 0 → the stack filled to 10, left 3 over and returned 10 then 0 without going negative.

**Evidence file / commit / location**

https://github.com/Ohio-Rizz/Bounty-Hunter-Game---Personal-/blob/main/Star%20Requirements/R05-Inventory%20or%20Structured%20Collection/README.md
