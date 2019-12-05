DBM supports user added sounds for more experienced users. There is no GUI for this feature as it's a more complex feature and having a GUI for it could confuse new users that may enable it without adding sound, which would then register blank sounds with libsharedmedia (LSM).

Right now, you must edit your own saved variables on a per character level to set number of installed custom sounds from 0 to whatever the appropriate number is. It will then register media which it will ASSUME is at following location (where X is numbered sound. This supports 0-9 only.):
> Interface/Addons/DBM-CustomSounds/CustomX.ogg

Sound files MUST be ogg format. I use this free online sound converter website https://audio.online-convert.com/convert-to-ogg

## Demo:

https://www.youtube.com/embed/Z3oslzyC2ok