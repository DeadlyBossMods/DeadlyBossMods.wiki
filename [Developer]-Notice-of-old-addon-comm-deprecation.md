# Summary
DBM changed it's addon comms 6 months ago from using addon prefix "D4" to "D5" due to a massive shakeup of args with primary focus to allow more robust and having more granular control over comm version on certain features using the new "protocol version" arg at start of comms. Below is full list of prefix changes for each game flavor
* Retail: "D4" to "D5"
* Classic Era/Vanila: "D4C" to "D5C"
* Classic BC: "D4BC" to "D5BC"
* Classic Wrath: "D4WC" to "D5WC"

The protocol version for most features is still at 1 (such as pull timers) but some features are already using higher ones so depending on what comm you want to read or send, you may have to check the args and protocol version of it to make sure you match things up properly. Going forward, DBM will never have a need to move prefix again even if args change for any reason thanks to the first arg always being protocol version which will allow any future changes to be smooth.

# Q and A
### "Why 6 months?"
The D4 prefix has been deprecated since February 2023 and was maintained for a period of 6 months for smooth backwards compatability with users stubbornly running older versions of DBM without updating and to allow appropriate time for 3rd party developers of other addons time to migrate to new communication for pull timers and the like. the backwards compat was finally removed in mid August 2023 since D4 usage is near extinct. Sadly, at least one addon still remains that's using D4 and not D5 with it's new protocol version arg to send pull timers and it's our hope that better documenting this with this wiki will help ensure that's quickly resolved.

### "Why not just keep backwards compat forever?"
Because if we keep it forever, other addons like Bigwigs are forced to keep it forever too. It's not just us that wanted to clean up deprecated code. Also, the new comms are just more robust in general and the reason old ones were deprecated wasn't just cause of protocol version but also because we realized how easy they can break from something as simple as blizzard accidentally forgetting to put realm name in sender (actually happened, broke DBM comms. Never again. The comms update has protections against this because on top of protocol version, it also sends player name and realm just in case). So TL/DR, we don't want people using the old comms and that's why we're not gonna let them use them anymore now that 6 months have passed.

### "Why specifically 6 months? why not longer?"
We felt 6 months was long enough for the backwards compat and so did other authors so it was

### "How come the prefixes are different between retail and classic?"
Primarily, it was done before core was unified to prevent users in classic who installed wrong DBM (retail) and not wanting it to flag classic version as out of date cause of retails higher versioning scheme. Now that core is unified and smarter this is actually no longer an issue so the classic prefixes COULD be deprecated too, but likely won't be for sake of compat. ANY future classics versions though (if they happen) will just use "D5" (ie cataclysm if it happens).