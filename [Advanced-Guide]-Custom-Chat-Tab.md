You can customize tab DBM outputs to by doing following commands

You run this to find tab number for tab you want.

`/run local i=1 while _G["ChatFrame"..i] do _G["ChatFrame"..i]:AddMessage ("I am chatframe "..i) i=i+1 end`

Then run this to set your chat tab to one you want, replacing X with number of tab you desire

`/run DBM.Options.ChatFrame = "ChatFrameX"`

# OLD Guide. There is now an option in config that lets you do this much easier via clicking a button then clicking which chat frame you want. Screenshots soon™