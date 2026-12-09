Midnight and Forever addons cannot access the combat log in game. Warcraft Logs and
`WoWCombatLog.txt` do not contain the in-game timeline and other event
information DBM needs, making them largely useless for this work. Timeline
events do not necessarily match combat-log events or their timing. DBM's debug
viewer can display the relevant information in game for screenshot analysis.

## Capture a pull

1. **Before the pull**, enable debug mode with `/dbm debug` if it is not already
   enabled. Confirm the message says debug is ON. Debug mode stays on across
   game sessions until you toggle it off, so do not repeat the command before
   each boss: doing so will turn it off and clear the retained logs.
2. After the kill or wipe, open the viewer with `/dbm dlog`.
3. Use the boss and pull menus to select the encounter you want to share. Pull
   labels include their duration, which can help identify the right attempt.
4. For the most useful contribution, set **Log filter** to **Level 3** so the
   capture includes all recorded levels. Level 2 is the Midnight default and
   is sufficient for most fights, but some need Level 3. Forever defaults to
   Level 3 and requires it.
5. Click **Capture**. Move your mouse away from the log immediately and keep
   other windows and UI elements from covering it. DBM will take the screenshots
   and advance through the pages automatically; do not scroll, click the viewer,
   or take other screenshots until capture finishes.
6. Find the images in your World of Warcraft **Screenshots** folder. Check that
   you have every page for the selected pull, from `ENCOUNTER_START` through
   `ENCOUNTER_END`, with no obscured or missing lines. If capture is interrupted
   or a page is missing, capture the pull again.

Example of the upper part of the debug log window (shown at Level 2):

![Debug log showing a selected boss and pull, storage limit, and log filter](https://raw.githubusercontent.com/wiki/DeadlyBossMods/DeadlyBossMods/images/midnight-debug-log-example.png)

The viewer retains a limited number of recent segments by default, including
General segments between pulls. Capture important pulls before they are replaced.
Turning debug mode off clears the retained logs, so wait until after capture to
toggle it off with `/dbm debug`.

You can leave debug mode enabled between sessions. It typically has no
noticeable performance impact, though retained logs use memory. Keeping it on
is useful for reporting unexpected bugs: enabling it after a problem occurs
cannot capture the events that led up to it.

### Optional: crop screenshots

You may crop the images to remove everything outside the log, but keep the
entire log window, including all lines and both ends of each line. Use a tool
that preserves the original resolution and image quality: do not resize,
resample, change the image format, or apply lossy compression. Keep the
originals in case a crop cuts off information.

## Share the screenshots

Put **all screenshots for the pull** in a folder and zip it. Share the ZIP on
the DBM Discord or attach it to a [GitHub issue](https://github.com/DeadlyBossMods/DeadlyBossMods/issues).
Include the boss, difficulty, and whether it was a kill or wipe. If public
attachments are unavailable on Discord, ask how to share the ZIP.

Screenshots can contain player names or other UI information. Review them
before sharing.
