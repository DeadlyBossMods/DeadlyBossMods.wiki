# History:

HudMap was an amazing addon developed by Antiarc at end of wrath. Intended to be somewhat of a replacement to AVR when blizzard broke AVR. AVR was a mod that drew on the WORLD using apis that were in game. Blizzard decided that was too powerful and removed apis and effectively killed AVR for good. HudMap was an alternative that did not draw on world but instead created a Heads Up Display that showed visual indicators of harmful debuffs or other things in a way that showed where in room they were compared to your current position and facing.

This stand alone addon was not maintained past cataclysm. It also did very little on it's own and required additional plugins to do fancy encounter stuff.

After that, it was abandoned again until MoP when VEM team reached out to Antiarc and requested permission to modified it to be built into their DBM fork. After, they again used mod the same way it was used in wrath and cataclysm. Convenient, since it did not needing external modules to make it actually useful, since it was already hooked directly into encounter mods. Their adoption was clever but I was never fond of the adoption. Their adoption still relied on Astrolobe just like original HudMap, and was woefully inefficient. Between those reasons and just the actual reason of time, I never considered doing anything similar with official DBM during Mists of Pandaria.

However, with VEM no longer being maintained as a fork and voice packs made for DBM instead to bring projects together, it left a hole for those wanting the Hud functionality back. I had hoped that VEM team could resurrect Hudmap as a stand alone once more, that could work in conjunction with DBM callbacks to deliver that experience. However, I was informed main VEM authors are no longer playing game nor have time to do this. In fact, they hardly have any time at all outside of simply making voice packs for DBM (which don't require any testing or game subscription).

# Warlords of Draenor through Legion:

So, to bridge this hole people have been clammering for, it left me with option I didn't really want to visit during Cataclysm or MoP; bring it into DBM. HudMap was kind of cpu heavy and still had Astrolobe which was even worse.  Reviewing it again in WoD though showed it was more easily doable using improved APIs in 6.0 to eliminate the issues that made HudMap overly resource heavy.

## HudMap integration process into DBM:
1. Astrolobe needed to go, and be replaced by built in map functions with better UnitPosition calls. Astrolobe alone is a cpu hug, and buggy mess. If you use Handynotes, you'll notice astrolobe increases game loading screen times substancially as well as a bug where Astrolobe consumes ridiculously high cpu usage in micro dungeon maps such as garrison mine.

2. HudMap needed to load and unload only when it was needed. not constantly be running like it was in VEM or HudMap stand alone.

3. CPU usage needed to come down when it was in use.

4. Not be mandatory.

### Results:
1. Astrolobe. GONE!

2. HudMap consumes ZERO cpu usage when not in use. Activates when needed, and deactivates when not. If a boss mod isn't using it, it's not doing anything.

3. Uses about 50% less cpu when in use, compared to stand alone Hudmap or VEM.

4. Has a ![DBM_hud_global_disable](https://www.deadlybossmods.com/dbm_images/DBM_hud_global_disable.jpg) single checkbox global disable that completely disables it in one click, so it is never forced, or difficult to disable.

5. Can also be disabled per mod, per spell, like any other option. So you can still use it on any fight you wish while disable on others.
https://www.youtube.com/embed/MoKXwrnFpjw?feature=oembed
	 
Special thanks to TOM_RUS for helping with conversion and lib removal.

Special thanks to Antiarc for original mod and concept and permission to carry on that work.

# Mid legion to present:

In patch 7.1 blizzard ended HUDMap in dungeons/raid forever with a single change to prevent position data being available. This was mostly to break other mods that went even further than hudmap did in terms of automation such as Exorsus Raid Tools. However, it wasn't possible to break one without breaking everything else relying on said apis. Since then, HUDMap remains in DBM but mostly dorment on retail.

DBM's HUDMap It was recently revived and updated with new 3rd party accessible APIs to allow 3rd party mods to make use of it's features. This allowd a new integration with Questie on WoW Classic and can be used outdoors in some of it's former splender. It also still supports "/dbm hud" slash command for use for basic arrows and other fancy functions that can be put to use outdoors.