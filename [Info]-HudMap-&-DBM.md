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

4. Has a ![DBM_hud_global_disable](http://mysticaloscom.siteprotect.net/images/DBM/DBM_hud_global_disable.jpg) single checkbox global disable that completely disables it in one click, so it is never forced, or difficult to disable.

5. Can also be disabled per mod, per spell, like any other option. So you can still use it on any fight you wish while disable on others.
https://www.youtube.com/embed/MoKXwrnFpjw?feature=oembed
	 
Special thanks to TOM_RUS for helping with conversion and lib removal.

Special thanks to Antiarc for original mod and concept and permission to carry on that work.

# Mid legion to present:

In patch 7.1 blizzard ended HUDMap in dungeons/raid forever with a single change to prevent position data being available. This was mostly to break other mods that went even further than hudmap did in terms of automation such as Exorsus Raid Tools. However, it wasn't possible to break one without breaking everything else relying on said apis. Since then, HUDMap remains in DBM but mostly dorment on retail.

DBM's HUDMap It was recently revived and updated with new 3rd party accessible APIs to allow 3rd party mods to make use of it's features. This allowed a new integration with Questie on WoW Classic and can be used outdoors in some of it's former splender. It also still supports "/dbm hud" slash command for use for basic arrows and other fancy functions that can be put to use outdoors.

# Developer API Calls:

**DBMHudMap:SetFixedZoom(yards)**

This should be used if you are adding objects to HUD over a great range. The default behavior of HUDMap is to zoom out until all tracked objects are within radius. This means if you are tracking objects that are 1000 yards apart for example, the objects would be so tiny on hud that you wouldn't really see anything meaningful. Calling this disables the huds dynamic scaling and sets it to a fixed radius size. To clear fixed radius and set it back to dynamic just call this function with any non number value or nil.

**DBMHudMap:SetFixedUpdateRate(interval)**

This sets the value of fixedOnUpdateRate which is a numeric value that tells HUDMap how often to refresh. The default value is 0.03 and I don't really recommend changing it much. Making rate slower doesn't save much cpu and making it faster doesn't make it that much more fluid. 0.03 was tested to actually be the most judder free refresh rate for 60fps displays. If you do add support for this, like I did when I wrote Questie integration, I suggest doing it via some kind of slider where user can find the most fluid update rate for the fps/refresh rate that they play at.

**DBMHudMap:RegisterPositionMarker(uniqueID, name, texture, x, y, radius, duration, red, green, bblue, alpha, blend, useLocalMap, LocalMapId):Appear()**

Probably main call you'd use if using HudMap if putting HUD markers on objects/locations in the world. This lets you register an object on the hud at specific world or local coords. If you set useLocalMap to true, then it expects LOCAL map ID (C_Map.GetBestMapForUnit) and map ID based coords. if useLocalMap is nil or false, it expects WORLD instance ID and coords (from UnitPosition/GetInstanceInfo). Internally, HUDMap will always use world/instance coords and is completely unaffected by map changes or even the map tampering classic does near instance portals. When Local coords are given DBM HUDMap just auto converts them using C_Map.GetWorldPosFromMapPos function that blizzard provides, allowing accurate local to world coords (well, as accurate as the local coords you plugin, more specific the better since certain map sizes can require some decimal places for precision)
You can also pass additional functions on this call such as :RegisterForAlerts, Pulse, Rotate, etc.

**DBMHudMap:RegisterRangeMarkerOnPartyMember(uniqueID, texture, person, radius, duration, red, green, blue, alpha, blend, canFilterSelf)**

This is main call you'd use if the object you're tracking is an actual persin in your group. This requires no coords and HUDMap handles all the tracking of unit. This is also a moving marker, meaning it follows target wherever they go. canFilterSelf being true tells HUD that if target is "player" unit ID, to basically set alpha to 0 making marker invisible. Tracking still happens but without visible marker. This is useful if you want to use the player as an anchor point but not have anything visible for it. You may do this if you are creating a line/edge between two points with player being one of them.

**markerObject:EdgeTo(point_or_unit_or_x, from_y, duration, r, g, b, a, w, texfile, extend)**

You use this function to draw a line from one hud marker to another. There is an example usage of this in the Questie Integration url at bottom. Basically the start point is an actual existing marker, which you get by calling DBMHudMap:GetEncounterMarker(uniqueID..name). The destination point can be handled 3 different ways. Using another existing marker/point table reference, using a specific unit in party, or simply using x or y coords (world). Depending on what you pass determines how some other args (like y) are handled so definitely look at the EdgeTo function in DBM-Core/HudMap.lua
You can clear an edge manually or you can destroy any of two points used in edge and the edge will automatically be removed by HUDMap if one of it's points were destroyed.

**DBMHudMap:FreeEncounterMarkerByTarget(uniqueID, name)**

This is probably easiest way to clear a marker you've put on the HUD but not the only way to do it. You may want to dive deeper into HUDMap code if you need to do anything more specific.

**DBMHudMap:FreeEncounterMarkers()**

Don't do this. You may think it's ok to wipe all HUDMarkers at once but you have to consider that another addon may also be using HUD. clear YOUR points manually with appropriate calls to make sure you don't accidentally wipe another addons markers.

**Code Examples:**

You can basically look at the Questie integration I wrote for some general usage ideas here: https://github.com/AeroScripts/QuestieDev/blob/master/Modules/QuestieDBMIntegration.lua