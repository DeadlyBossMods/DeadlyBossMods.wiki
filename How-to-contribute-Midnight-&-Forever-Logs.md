Midnight and Forever addons cannot access the combat log in game. Warcraft Logs
and `WoWCombatLog.txt` do not contain the in-game timeline and other event
information DBM needs. You can help by sharing a screenshot export from DBM's
debug log.

## Open the log window

**Before the pull**, enable debug mode with `/dbm debug` if it is not already
enabled. Confirm that the message says debug is **ON**. Debug mode stays on
across game sessions; using the command again turns it off and clears retained
logs.

After the kill or wipe, type `/dbm dlog` to open the log window:

![DBM debug log window](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/Log_Window_Full.PNG)

The default log filter and other settings are fine. You don't need to change
them unless a developer asks you to.

## Select the boss and pull

Use the first menu to select the boss:

![Selecting a boss](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/Log_Window_Select_boss.PNG)

Use the second menu to select the pull you want to share. The pull number,
difficulty and duration can help you identify the right attempt:

![Selecting a pull](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/Log_Window_Select_pull.PNG)

DBM retains a limited number of recent segments, including General segments
between pulls, so export important pulls before they are replaced.

## Export the screenshots

At the bottom of the window, select **Binary (machine-readable)** and click
**Export to screenshot**:

![Binary capture selected beside the export button](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/Log_Window_Binary_Capture.PNG)

DBM will report how many screenshots were saved. Find them in your World of
Warcraft **Screenshots** folder. A capture looks like this:

![Example of an exported capture](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/Example_Screenshot.png)

A pull may produce more than one screenshot. Make sure you have **all** the
files for that export; if any are missing or the export failed, export the pull
again. Keep the original PNG files unchanged: do not crop, resize, or convert
them.

## Share the screenshots

Put **all screenshots for the pull** in a folder and zip it. Share the ZIP on
the DBM Discord or attach it to a [GitHub issue](https://github.com/DeadlyBossMods/DeadlyBossMods/issues).
Include the boss, difficulty, and whether it was a kill or wipe. If public
attachments are unavailable on Discord, ask how to share the ZIP.

Captures will not contain any personal information of any kind outside of player names for raid members. No part of screen is captured beyond the encounter logs.
