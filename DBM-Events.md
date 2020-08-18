== List of events ==
=== Timers ===
* DBM_TimerFadeUpdate
  * Returns;
  * ID: ID of the timer object
  * SpellID: The tracked SpellID
  * modID: The mod which registered the timer
  * Fade: True or nil if fade is enabled
  * Name: Timer object name
* DBM_TimerStart
* DBM_TimerStop
  * Fired when a timer object is stopped. Returns;
  * ID: ID of the timer object
* DBM_TimerUpdate
  * Fired when a timer object has been updated (time has changed). Returns;
  * ID: ID of the timer object
  * Elapsed: How much time has elapsed
  * Modified: How much time has been reduced or extended

=== Warnings ===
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