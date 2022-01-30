## List of events
### Timers
* DBM_TimerFadeUpdate
  * Returns;
  * **ID**: Internal DBM timer ID
  * **SpellID**: The tracked SpellID
  * **ModID**: Encounter ID as string, or a generic string for mods that don't have encounter ID (such as trash, dummy/test mods)
  * **Fade**: True or nil, whether or not to fade a bar (set alpha to usersetting/2)
  * **Name**: Timer object name
* DBM_TimerStart
  * Returns;
  * **ID**: Internal DBM timer ID
  * **Msg**: Timer Text (Do not use msg has an event trigger, it varies language to language or based on user timer options. Use this to DISPLAY only (such as timer replacement UI). use spellId field 99% of time
  * **Timer**: Raw timer value (number).
  * **Icon**: Texture Path for Icon
  * **Type**: Timer type (Cooldowns: cd, cdcount, nextcount, nextsource, cdspecial, nextspecial, stage, ai. Durations: target, active, fades, roleplay. Casting: cast)
  * **SpellID**: Raw spellid if available (most timers will have spellId or EJ ID unless it's a specific timer not tied to ability such as pull or combat start or rez timers. EJ id will be in format ej%d
  * **ColorID**: Type classification (1-Add, 2-Aoe, 3-targeted ability, 4-Interrupt, 5-Role, 6-Stage, 7-User(custom))
  * **ModID**: Encounter ID as string, or a generic string for mods that don't have encounter ID (such as trash, dummy/test mods)
  * **Keep**: True or nil, whether or not to keep bar on screen when it expires (if true, timer should be retained until an actual TimerStop occurs or a new TimerStart with same barId happens (in which case you replace bar with new one)
  * **Fade**: True or nil, whether or not to fade a bar (set alpha to usersetting/2)
  * **SpellName**: Sent so users can use a spell name instead of spellId, if they choose. Mostly to be more classic wow friendly, spellID is still preferred method (even for classic)
  * **MobGUID**: If it could be parsed out of args
* DBM_TimerStop
  * Fired when a timer object is stopped. Returns;
  * **ID**: Internal DBM timer ID
* DBM_TimerUpdate
  * Fired when a timer object has been updated (time has changed). Returns;
  * **ID**: Internal DBM timer ID
  * **Elapsed**: How much time has elapsed
  * **Modified**: How much time has been reduced or extended
* DBM_SetStage
  * Fired when a state change occurs. Returns;
  * **Mod**: Mod that fired the event
  * **ModID**: Mod ID
  * **Phase**: Number for the current phase
  * **EncounterID**: Encounter ID if available
  * **Phase Total**: Total number of times SetStage has been called since combat start

### Warnings
* DBM_Announce
* DBM_Debug
* DBM_Kill
* DBM_MusicStart
* DBM_MusicStop
* DBM_partyJoin
* DBM_partyLeave
* DBM_PlaySound
* DBM_Pull
* DBM_raidJoin
* DBM_raidLeave
* DBM_Wipe