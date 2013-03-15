**There is now a lite version, which does not hide items other than misc. potions and quivers but just adds aesthetic changes. Changes marked with † on the list below DO NOT occur in the lite version.**

This is the custom BH item display configuration I have been using for the new ladder. Some of you may think you already have your hands on it, but this one is the newest revision and has fixed a few problems. 

Well, what does it do?

It isn't _drastically_ different to the vanilla BH configuration, but here are the main changes, ones which are aimed at reducing clutter and making it easier to see valuable items:

*Updated for Revision 3*

* All potions and scrolls have indicators and have had their names shortened
* Potions appear as 'H1', 'M2', 'R1', 'H4', 'M5' etc. depending on their quality 
* As examples: Super Healing Potions appear as a red H5 and Full Rejuvenation Potions appear as a purple R2
* All gems have colour specific indicators with truncated names
* All runes are shown in orange with the following indicators:
* Grey: El -> Fal, Red: Lem -> Vex, Purple: Ohm -> Zod
* All runes above Lem (inclusive) appear on the minimap as an orange square
* †All rare, set and unique items appear on the minimap and have the following indicators:
* Grey: Normal, Red: Exceptional, Purple: Elite
* †All charms and jewels appear on the minimap as a blue square
* Charms and jewels have their ILVL's shown in white text for better visibility
* Minor aesthetic changes in regards to ILVL, eth and rune number placement
* Removal of the following clutter items: Keys, Arrows, Bolts, Antidote Potion, Thawing Potion, Stamina Potion, Strangling Gas Potion, Rancid Gas Potion, Choking Gas Potion, Fulminating Potion, Oil Potion, Exploding Potion. Please note you can still purchase and use all of these items if you wish (there will just be no text where their name usually is)
* †Removal of ALMOST ALL* inferior, normal and magic types of Normal and Exceptional items*

\*Please check the config file to see what is shown (mainly runeword bases and vendor trash)

Please let me know if I've missed any items that shouldn't be hidden or some that should be. In any case, I have written my configuration so that it should be quite easy to add in any exceptions you desire.

HUGE thanks to underbent for his consistent updates to BH for slashdiablo, and for his wiki pages on how to configure BH. Check them out and customize it to whatever you want.

Let me know of any questions or suggestions to improve. This config is just a guideline! Customize it however you want. I plan to make one or two different versions (one with zero clutter and possibly a 'lite' version with just minor aesthetic display and map changes).

Modify it to your heart's content, everyone has their own personal preferences and won't like everything in these configs. Have a read of underbent's Item Display wiki if you're unsure of how. 

**MODIFYING**

Want gems to still display their type (i.e. Flawless Amethyst instead of Flawless)? 

Simply change the text in the appropriate lines to %NAME%. For example, amethysts (157, 128 in lite):

    // Amethysts
    ItemDisplay[gcv]: %PURPLE%o %WHITE%Chipped
    ItemDisplay[gfv]: %PURPLE%o %WHITE%Flawed
    ItemDisplay[gsv]: %PURPLE%o %WHITE%Normal
    ItemDisplay[gzv]: %PURPLE%o %WHITE%Flawless
    ItemDisplay[gpv]: %PURPLE%o %WHITE%Perfect

Becomes:

    // Amethysts
    ItemDisplay[gcv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gfv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gsv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gzv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gpv]: %PURPLE%o %WHITE%%NAME%

Pit of a pain in the ass, yes, but to keep the colour coded indicator it must (*I think*) be done this way. Alternatively, you can remove the entire gem section to remove colour coding.

**INSTALLING**

Seeing as there are now multiple revisions (and will be in the future), I am just going to put up pastebins for each BH.cfg, instead of bulkily posting the code here. Just overwrite your current BH.cfg (or if you know what you are doing, paste the appropriate sections and modify it to your liking).

**NEWEST**

[Revision 3.2](http://pastebin.com/3DtwMhxT)

[Lite Revision 1](http://pastebin.com/2aWPUCB1)

Old

[Revision 2](http://pastebin.com/fitMX8Nx)