This is list of option keys that were changed in latest release (https://github.com/DeadlyBossMods/DBM-Retail/commit/3f582157ccda4c8dd2264ba19816d344eea48195) to facilitate better unified WA compatability going forward when the DBM and BW triggers are merged in Weak Auras addon. If you made weak auras targeting DBM callbacks using old spellids, use this list to migrate them so that your Weak aura is compatible with both addons in an upcoming Weak auras addon update

### Old Key on left, new key on right
# Aberrus
**Kazzara**
* [406516] = 407196
* [406525] = 407196
* [404744] = 404743

**The Amalgamation Chamber**
* [405016] = 405036
* [405641] = 405642

**The Forgotten Experiments**
* [405042] = 407327
* [405391] = 405392

**Assault of the Za'qali**
* ["ej26217"] = 397383
* [410535] = 401516

**Zskarn**
* [404007] = 404010

**Magmorax**
* [402989] = 402994
* [409238] = 409093

**Echo of Neltharion**
* [402116] = 402115
* [406222] = 401998
* [404038] = 405433

**Scalecommander Sarkareth**
* [401642] = 401680
* [401325] = 401330
* [411236] = 411241
* [403517] = 403520
* [408422] = 408429
* [405022] = 405486

# Vault of Incarnates

**The Primalist Council**
* [374021] = 372279
* [370991] = 397134
* [374043] = 374038

**Sennarth**
* ["ej24899"] = -24899
* [373027] = 373048

**Kurog Grimtotem**
* [390548] = 372158
* [374022] = 374023
* [372456] = 372458
* [391055] = 391056

**Broodkeeper Diurna**
* [375842] = 380175
* [380176] = 392194

**Raszageth**
* [377658] = 395906
* [378829] = 377497

# In addition, following changes have also been made
* If you were using timer text on any CD timer, the "~" is now stripped from text in callback handler. This makes it easier to match timer text. Note, it's still strongly discouraged to use text matching when you can use ID/key and count to match specific timers instead.
* In current and future mods, the option key for encounter journal keys will now use journal Id number with a "-" in front of it instead of the old "ejXXXX" format of before. Old mods are migrated on case by case basis. If anything becomes current content in timewalking or M+, it'll be migrated to -1234 format.

* Timer "type" has been simplified.
1. "cd" = any timer that's a cooldown. straight forward
2. "stage" = any timer that's for a stage such as stage ending, next stage, Rp timers, or combat begins/warmup timers.
3. "target" = any timer that is for an event or debuff affecting a specific target such as "debuff on playername" timer or "debuff fades" timer which is basically same thing but for self.
4. "cast" = any timer that's for either an incoming cast, or an active cast channel such as a cast bar for incoming frostbolt or a cast bar for a channeled whirlwind
5. "pull", "break", and "berserk" have own classifications now and is pretty straight forward.