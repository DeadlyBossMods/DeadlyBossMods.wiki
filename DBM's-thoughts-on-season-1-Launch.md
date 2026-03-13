### My biggest concern with how things are shaping up now come down to two core issues:
1. Encounter devs choosing which abilities are important for the player and being extremely inconsistent about it. Encounter devs decide what warnings are shown and what emphasize they are shown at, often choosing to show as little as possible.
2. Inability to toggle bars/alerts when using official api

### As it stands now:
1. ENCOUNTER_WARNING: Users are already asking why important abilities have no text alerts at all. I'm having to explain that when using official api, design has all the authority on what's flagged and what isn't. My understanding is design wants to avoid spam, I understand sentiment. But as someone who's been one providing that functionality to players for nearly 2 decades, you tackle this with player agency.
   - Provide option to show or hide and then make it easy for players to do so with as few clicks as possible (such as choosing defaults based on tank or damage or healing role by default in one click). Every ability important enough to have a timer, is important enough (to somebody) to have text and should be flagged.
2. TIMELINE: Timers have literal opposite problem as texts. Every ability under sun has a timer (and it should). But again, players don't have agency to toggle them. While users lack ability to opt into options for any ability text, they also lack ability to opt out of options on timer side of things
   - This is tackled exactly same way as #1. 

### Elephant in room:
* All these problems go away by just ignoring blizzard api and hardcoding timers and text alerts. It just requires solving for x. x being ability id/name. Basically an annoying amount of algebra by taking timer duration, severity, fight duration, and analyzed cast orders. Any non secret variable to solve for what ability the timeline event is for. Trying to combat it by secreting even more is an impossible engineering solution since there are many creative solutions to every counter that have already been considered such as scheduling, if timer duration becomes secret.
* The end result is that boss mods can simply ignore api and hard code timers and texts to solve all of above issues. Users can once again toggle any alert they want on or off, and any timer they want on and off. This will be the path everyone, including DBM, goes for. Player agency is always king and will always be the driving force..

### Hardcoded mods provide:
* Restore player agency to toggle on/off anything they want or don't want to see
* improve accessibility. Even though sound registration apis are nearly perfect (player agency over what does or doesn't have sounds, most abilities supported via timeline). This doesn't help players who can't hear alerts. They rely on text.
* Restore ability for spell renaming. I know design and ion have a hard stance against this, but the fact it's still possible means it will still be done.
* Will be limited to those who have best analysts and coders on hand initially. in other words, hardcoded mods that are superior to api driven mods will be limited in house to RWF first and foremost and provide competitive advantages against each other and players not in race. This actually still puts a gap between those who have and those who have not, leaving things exactly as they were prior to midnight and exposing that Blizzard has not achieved their goals yet. This gap eventually closes when private hardcoded modules become public, just as in the past before, after race ends. However, it will be well perceived and felt by all.

### Proposition:
 - **Short term**:
   - In light of recent api news. Most issues will not be resolved in 12.0.5 or even 12.0.7 and we're looking at many months until 12.1 when enough polish is on encounter api. I propose the immediate de-secret spellid/spellname on event timeline and warning apis. the hardcodes will happen regardless, as it's clear at this point officially using api has limitations to both accessibility and player agency that are too steep to ignore. This will resolve needing skilled analysts to solve for x.
   - The code to hard code timers/alerts will also be much more straight forward "if spell = x then show text/timer". Meaning immediately access to these features comes quick and to all without gatekeeping.
   - Gap of have and have nots gets much smaller. This serves as a temporary stopgap until encounter api is more mature to solve for the above issues.
 - **Long term**:
   - If design can make sure to flag every warning, just as they already are for timeline, no gaps will be left in coverage for feature accessibility.
   - if apis exist to toggle which texts and timers are shown, both to addons and in game tools, players have agency that makes them happy with functionality. if this is achieved at a bare minimum, the gap between hardcoded mods and api driven mods is far more narrow.
   - Once that's achieved, spellid/name can be re-secreted (or left as is if season 1 results are satisfactory). Would it make hardcodes go away for those desperate to rename abilities. no. But it will ensure those without access to most skilled analysts and coders don't feel time gated for feature parity. It will also avoid burnout from addon developers as a whole who feel like they're being forced to do more work for same results, just for the sake of it.
   - It is worth revisiting stance on spell renaming though. If an official api was added for that as well, hardcoded mods will be all but eliminated and cat and mouse arms war can effectively end. However, solving the bigger gaps solves majority of it.

### What players should expect:
* Addons will likely initially use Blizzard api at start of race/tier until data collection verifies timers. Rarely do PTR values make it to live without changes. Verification and implimentation will vary based on encounter difficulty and availability of logs. Normal/Heroic will likely come first. Mythic will likely be the one most gated during RWF. LFR it depends on how different it is from normal. If it's radically different authors might not bother. If it's same or at least relative enough to normal then those harcodes should come quick.
* This means initially even if UI shows checkboxes for turning options on or off, those toggles may not actually take effect right away and you might not have control over what warnings or timers do or don't show.
* Set sounds of course will work out of box since those rely on a diff api that only registers sound if it's set so unsetting option also unsets sound.
* Anytime a fight is hotfixed where timers or ability orders change, hardcodes will be rendered useless until updated again. DBM (and probably other addons) will likely implement some sort of validation where if an unexpected value is seen, to ignore hardcode and fallback to blizzard api to leave mods in functional states until hardcode can be restored.