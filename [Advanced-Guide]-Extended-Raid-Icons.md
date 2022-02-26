# Feb 2022 Update:
Blizzard chose took option 1 (as predicted) and decided to remove the half finished feature instead of finishing it. RIP icons 9-16 which existed in code for many years, but second an addon tried to finish code with actual art, blizz murdered the code they themselves created :\. As such, it's no longer possible to extend icons beyond 8. Leaving this article mostly for historical reference.

# History:
For many years, the wow api has actually supported up to 16 raid icons internally in it's code. The combat log was updated so bitflag could include more than 8, the api actually supports and understands icon coords for 9-16 on UI-RaidTargetingIcons.tga and the ui even understands UI-RaidTargetingIcon_%d 9-16. The only thing missing really, are the actual textures. Why blizzard never finished this is beyond me. They've left it in a near complete state for years.

# Where does DBM come in:
DBM now bundles a set of 3rd party textures (credits to [hankthetank](https://www.wowinterface.com/downloads/info16243-Raidicons.html#info) that add the missing data for blizzards unfinished implementation to function. These have to be manually installed and then an extra checkbox in advanced options ticked to fully enable feature. After doing so, many mods will show additional options to set icons on things that were previously invisible to UI.

# Caveats:
Unfortunately, textures can't automatically be installed for you as it's not technically part of addon. This is why, by default, DBM does not assume you've performed this manual installation and features related to it will not run until you've clicked a checkbox that confirms you want to use extended icons and confirm you've done the manual installation of texture files.
Even beyond that, any icon option within a boss mod also has options that use the extended icons off by default and will require careful consideration when enabling. This is because no one else can see icons either unless they too install the textures for them.

# Is this an exploit?
It's technically not an exploit and I don't see it resulting in any player actions but more than likely one of two situations will occur.
1. Blizzard could remove the code that allows referencing to icons 9-16 in first place.
2. Blizzard will finish the api and actually add the missing textures themselves (in some form).
While I hope for 2 (and hope this adds more pressure to do so), the 1 is more likely

# How to install:
1. After DBM has been installed, navigate to the World of Warcraft "Interface" folder. Then right click "Addons" and choose to open it in a new window
2. Navigate into the DBM-Core folder inside of addons folder (which if done right should be in a new window)
3. Within that folder you'll see a folder named "extended_raid_icons_open_enclosed_readme" open that folder
4. You will see a folder named "TargetingFrame" . Drag that folder from the 2nd window and into the "Interface" folder that should still be visible in your first window. To be VERY clear, "TargetingFrame" does NOT go inside addons folder. When you are done, you should now see "TargetingFrame" inside "Interface" folder underneath the "Addons" folder.
5. Now that textures are properly installed, within the game itself do "/DBM" then click on "options" at top and then "Extra Features" section. Scroll to bottom and the last checkbox should be to enable extended icons.
6. Upon clicking that, you've now told DBM the textures are installed and from here on it'll tell the infoframe and announce object that it's ok to display these icons when using these features. In addition, some boss mods will now show additional "Set Icon on <spell>" options that weren't visible before. I highly suggest reading caveats though before enabling any boss mod options.

# TL/DR:
1. You can extend icons available in game from a total of 8 to a total of 16 with a little bit of work.
2. Not everyone can see the icons though if you use them, unless they've also followed same steps to extend them. As such it's really only recommended if it's done as a group effort. This is why it's listed as an advanced feature.
3. While this remains functional for now, it may not remain so due to fact that it's basically leveraging an unfinished feature blizzard started but never finished. I hope it encourages them to finish it though, as opposed to removing it.