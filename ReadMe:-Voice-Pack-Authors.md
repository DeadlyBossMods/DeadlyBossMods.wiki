Voice Pack TOC File:


"## X-DBM-Voice: 1" Enables voice pack detection

"## X-DBM-Voice-Name" Should be long name you want to appear in dropdown menu

"## X-DBM-Voice-ShortName" should be short name that matches folder name after DBM-VP. So for example, DBM-VPHarry would be "Harry" for a short name.

"## X-DBM-Voice-Version" should be a single number identifying whether or not the voice pack is new enough to enable special warning sound filter.

* Version 1: Contains All files in Highmaul currently present in DBM 6.0.10
* Version 2: Contains All files in Highmaul currently present in DBM 6.0.11 and 6.0.12
* Version 3: Contains "Interrupt 5" sound file for Blackrock Foundry Release. DBM 6.0.14
* Version 4: Contains thogar sounds for blackrock foundry.
* Version 5: Contains media for Hellfire Citadel
* Version 6: Contains media for Emerald Nightmare
* Version 7: Contains media for Nighthold
* Version 8: Contains media for Antorus
* Version 9: Contains media for Eternal Palace
* Version 10: Has new media for Nyalotha
* Version 11: Has new media for 9.0 Dungeons and Castle Nathria
* Version 12: Has new media for 9.2 Sepulcher of the First Ones and several renames and deleted files ( [See here](https://github.com/DeadlyBossMods/DBM-Voicepack-Demo/commit/78054100b32956449e80505067ce7b0f67ef2e0f) ) . Alternatively, if you are upgrading voice pack from V11 you can run win or mac script from here https://gist.github.com/QartemisT/47a0b1e7b7936c4d1e61de8a3ed24546 from within the voice packs folder. Then when done just add the three new files "pone" - (phase one), "breaklos" - (break line of sight"), "movemelee" - (move to melee), "harmonic" - (harmonic), "melodic" - (melodic), and "bombyou" - (bomb on you)
* Version 13: Has new media for 10.0 Dragonflight ("chainboss", "movetopillar")
* Version 14: Has new media for 3.4.2 Wrath Classic ("changecolor", "movetoboss", "movetomob") and Dragonflight 10.1.0 ("getupwind", "breakvine", "helpspirit")
* Version 15: Has new media for Dungeon updates ("movetopool", "getknockedup") and Dragonflight 10.2.0 ("frontal", "flameyou", "shadowyou", "seedyou", "incomingdebuff")
* Version 16: Has new media for Ruby Sanctum and Sunken Temple (Season of Discovery) ("dpsstop.", "dpshard", "dpsmore", "dpsslow")
* Version 17: Has new media for Mist of Pandaria: Remix and 11.x content (dungeons and first raid). ("movetostatue", "redyou", "blueyou", "purpleyou", "orangeyou", "yellowyou", "movetoweb", "movetoegg", "debuffyou", "paranoiayou", "rageyou", "findclearvent", "movetoflamethrower", "soakbeam", "runovermobs", "movetotendrils", "rollincoming", "enteringcombat", "leavingcombat")
* Version 18: Has new media for Retail 11.1 content. ("chargethroughbomb", "screwup", "sparktowater")
* Version 19: Has new media for retail 12.0 content. ("absorbyou", "arrowyou", "barrieryou", "beamincoming", "beamyou", "behindice", "bleedyou", "bouncer", "changeplatform", "cleaner", "colorchange", "colorchangesoon", "curseyou", "darknessyou", "dawncrystal", "devotionaura", "dotyou", "entertainer", "fearyou", "fixateyou", "frontalyou", "gloomincoming", "gloomyou", "graspyou", "kickorstopcast", "kite", "leapyou", "lightsoak", "lightyou", "lightrifts", "markyou", "movetoarrow", "movetobeam", "orbsincoming", "peaceaura", "raidsplit", "riftyou", "runesincoming", "runeyou", "runtotrap", "server", "silenceyou", "slamincoming", "soakincoming", "speedyou", "stunyou", "tankcombo", "trapsincoming", "usegate", "voidsoak", "voidyou", "wrathaura")
* Version 20: Has new media for retail 12.1 content. ("eggyou", "frostyou", "holdingdeadlyorb", "holdingorb", "movetofire", "movetofrost", "movetopartner", "poisonyou", "slowyou")

You can also find a full list of all media files at https://github.com/DeadlyBossMods/DeadlyBossMods/blob/master/DBM-Core/VoicePackSounds.lua

"## X-DBM-Voice-HasCount: 1" Enables voice pack countdown injection. Voice pack supports adding it's own countdown to dbm countdown options.

Example TOC File:

```
## Interface: 120007, 120100, 50504, 40402, 30405, 38002, 20506, 11509
## Category: DBM
## Title:|cffffe00a<|r|cffff7d0aDBM Media|r|cffffe00a>|r |cff308530Voicepack VEM|r
## Title-ruRU:|cffffe00a<|r|cffff7d0aDBM Медиа|r|cffffe00a>|r |cff308530Голосовой пакет VEM|r
## Title-koKR:|cffffe00a<|r|cffff7d0aDBM Media|r|cffffe00a>|r |cff308530음성팩 VEM|r
## Title-zhCN:|cffffe00a<|r|cffff7d0aDBM Media|r|cffffe00a>|r |cff308530VEM语音包|r
## Title-zhTW:|cffffe00a<|r|cffff7d0aDBM Media|r|cffffe00a>|r |cff308530VEM語音包|r
## DefaultState: enabled
## RequiredDeps: DBM-Core
## Author: Chouu, Iceoven
## Version: 1.0
## X-DBM-Voice: 1
## X-DBM-Voice-Name: VEM English Female
## X-DBM-Voice-ShortName: VEM
## X-DBM-Voice-Version: 20
## X-DBM-Voice-HasCount: 1
```

File structure:
You can learn proper file structure by following the VPDemo
https://www.curseforge.com/wow/addons/dbm-voicepack-demo

## Additional Information:

* The special warning sound filter will only work if Voice Pack version is accepted by current DBM version, to ensure no situations where users have both missing special warnings AND missing voices. The voice pack will still be full functional and is never disabled by DBM.
* Only the special warning sound filter is disabled and user presented with an message that their voice pack may be out of date and to look for an update. Do not set this version higher to avoid filter disable or user message if your voice pack is missing files needed by encounter modules.
* Countdown sounds can now be injected into countdown options if files 1.ogg through 10.ogg are placed within "count" folder inside your voice pack. DBM will auto add these sounds to countdown options if you have ## X-DBM-Voice-HasCount: 1.
* If your voice pack is ONLY a countdown. Do not add X-DBM-Voice-Version field, or if you do, set version to 0
* Curse client will fail to distribute your updates if there aren't any lua or toc changes in code. New media files won't trigger updates. Best way to do this is to just use `## Version:` field in toc file. Incremented every update. This isn't a requirement on my end (DBM) but ensures mod updaters recognize new versions correctly and apply updates.