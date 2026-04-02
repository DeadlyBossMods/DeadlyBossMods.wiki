## How to contribute Midnight Logs

## Table of Contents
- [Changes in Midnight](#changes-in-midnight)
- [Limitations on In-Game Recording Tools](#limitations-on-in-game-recording-tools)
- [How You Can Help Collect and Contribute Logs to DBM](#how-you-can-help-collect-and-contribute-logs-to-dbm)
- [TL/DR Instructions](#tldr-instructions)
- [Screenshots of good log captures](#screenshots-of-good-log-captures)

---

### Changes in midnight:
* The biggest change in midnight is that out of game logging tools such as transcriptor and even warcraftlogs have severely reduced usefulness in midnight thanks to the usage of secrets api and removal of in game combatlog access for addons. This means we can't just look at warcraft logs and see "when spell id 12345 is cast using SPELL_CAST_START, it's ability x and ability x has a 40 second cooldown so start a 40 second bar whenever we see SPELL_CAST_START 12345 in game" like we used to in the past.
* Now, when a spell is cast in game we see a blizzard event telling us to start a bar using a secret spellid with a secret spellname and secret icon using a non secret duration. Now we have to solve for x, x being what spell it is using a combination of factors like the non secret duration, how long fight has been active, what the previous resolved cast was, time since last cast, etc. Basically a bunch of computational stuff to take every non secret until we've pieced enough information together to de-secret the spellid/name.
* So, since transcriptor can't record secrets in any meaningful way and warcraftlogs doesn't record the non combat log pieces, addon developers (DBM included) developed in game tools that ARE able to record secrets.

### Limitations on in game recording tools:
* The biggest limiter on in game recording tool is what is allowed and not allowed with secrets. You are allowed to show secrets and that's it. You cannot read them, you cannot export them, you cannot copy and paste them. Basically there is no way to extract them from a visible frame. This makes it a bit more of a PITA to actually collect logs in a traditional way. That said, it's still possible with a little extra work and many addon authors, including DBM have developed solutions to do just that.

### How you can help collect and contribute logs to DBM:
* By default, dbm's debug tools are not enabled by default since that wouldn't be practical. While they are not resource heavy by any means (like literally you won't notice a difference at all), we still don't want the mod shipping in debug mode by default.
* So first step you must do to contribute logs is to opt into DBM's built in debug mode. To do that, simply do **`/dbm debug`** and you will be greeted with a message confirming debug mode was enabled. This setting persists through sessions so it will remain on through reloads and relogs until toggled back off.
* From now on, all you have to do, after beating (or wiping) to a boss, is do **`/dbm debuglog`** to bring up a specialized log that will show a bunch of events and has 4 buttons on right for scrolling (it also supports mouse wheel scrolling).
* After you bring up the debuglog, you'll want to scroll until first event is ENCOUNTER_START for encounter you're wanting to capture log for. This is the first event of any encounter and most important thing to line up correctly.
* After that, you screenshot the log itself either using built in windows or MacOS tools that let you select what you want to capture for more precise clipping or just use wows built in screenshot too with print screen key (although that will capture entire wow screen and not just log.
* Now for the more annoying part. Most encounters, especially raid, will not fit entire log into a single screen shot. If ENCOUNTER_END isn't visible in same screenshot as ENCOUNTER_START, you have to hit the page down button on right side of log (one denoted by "vv") then capture the next set of events. You keep going until you've captured the ENCOUNTER_END events. This is, admittedly, very annoying because some longer fights like crown can take up to 12 full screenshots for a single pull.
* After all screenshots for a selected pull are captured, simply toss em in a folder and zip em up then come by discord and say you have a log to share. Feel free to @mysticalos to get attention faster for this and you'll likely receive a discord DM so you can share the zip file (file posting in public channels on DBM server itself is disabled for user safety). You can also just open a ticket on github and attach zip there explaining you're contributing a log.

### TL/DR Instructions of above:
1. Enable debug mode (if not already enabled) with **`/dbm debug`**
1. Pull up **`/dbm debuglog`** after any fight and screenshot everything from ENCOUNTER_START to ENCOUNTER_END. Use the page down button (labeled with "vv") after lining up first screen shot with ENCOUNTER_START at first line to ensure each additional page is lined up and not missing or duplicating any events.
1. Toss all images for that pull into a folder, zip it up and either come by discord or open a ticket here on github saying you are contributing debuglog for <x> boss.

### Screenshots of good log captures:

Full Log in single screenshot:
<img width="876" height="433" alt="IckandKrick" src="https://github.com/user-attachments/assets/ab2495c8-10e4-4e8a-97c2-33c71aadcda3" />

Full Log that took two screenshots:
<img width="1142" height="734" alt="ForgemasterGarfrost1" src="https://github.com/user-attachments/assets/0db309b9-3512-415e-b6d9-340fa61f470d" />

<img width="1144" height="73" alt="ForgemasterGarfrost2" src="https://github.com/user-attachments/assets/dffb9b31-d94d-4bec-aa79-ee200c537628" />
