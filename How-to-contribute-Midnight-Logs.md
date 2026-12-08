Midnight restricts access to some encounter information, so ordinary combat logs
alone may not contain everything DBM developers need. DBM's debug viewer can
display that information in game, where screenshots can be shared for analysis.

## Capture a pull

1. **Before the pull**, enable debug mode with `/dbm debug` if it is not already
   enabled. Confirm the message says debug is ON; the command toggles it.
2. After the kill or wipe, open the viewer with `/dbm dlog`.
3. Use the boss and pull menus to select the encounter you want to share. Pull
   labels include their duration, which can help identify the right attempt.
4. Set **Log filter** to **Level 3** so the capture includes all recorded levels.
5. Click **Capture**. Move your mouse away from the log immediately and keep
   other windows and UI elements from covering it. DBM will take the screenshots
   and advance through the pages automatically; do not scroll, click the viewer,
   or take other screenshots until capture finishes.
6. Find the images in your World of Warcraft **Screenshots** folder. Check that
   you have every page for the selected pull, from `ENCOUNTER_START` through
   `ENCOUNTER_END`, with no obscured or missing lines. If capture is interrupted
   or a page is missing, capture the pull again.

The viewer retains a limited number of recent segments by default, including
General segments between pulls. Capture important pulls before they are replaced.
Turning debug mode off clears the retained logs, so wait until after capture to
toggle it off with `/dbm debug`.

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
