**Some of the information on this page may be a little outdated for BH 0.1.5 of which one revision (5.0) has been made for use in early ladder.**

**There is now a lite version, which does not hide items other than misc. potions and quivers but just adds aesthetic changes. Changes marked with † on the list below DO NOT occur in the lite version.**

This is the custom BH item display configuration I have been using for the new ladder. I've been updating regularly to correct mistakes and improve it, so check back often.

What does it do?

It isn't _drastically_ different to the vanilla BH configuration, but below are the main changes, ones which are aimed at reducing clutter and making it easier to see valuable items.

**Item text**

* All potions and scrolls have indicators and have had their names shortened
* All gems have colour specific indicators with truncated names
* All runes are shown in orange with the following indicators:
* Grey: El -> Fal, Red: Lem -> Vex, Purple: Ohm -> Zod
* †All rare, set and unique items have indicators based on their quality (Grey: Normal, Red: Exceptional, Purple: Elite)
* Charms and jewels have their ILVL's shown in white text for better visibility
* Minor aesthetic changes in regards to ILVL, eth and rune number placement
* Removal of the following clutter items: Keys, Arrows, Bolts, Antidote Potion, Thawing Potion, Stamina Potion, Strangling Gas Potion, Rancid Gas Potion, Choking Gas Potion, Fulminating Potion, Oil Potion, Exploding Potion. Please note you can still purchase and use all of these items if you wish (there will just be no text where their name usually is)
* †Removal of ALMOST ALL* inferior, normal and magic types of Normal and Exceptional items

\*Please check the config file to see what is not removed (mainly runeword bases and vendor trash)

**Minimap**

The following items will appear on the minimap:

* Runes Lem -> Vex: Red
* Runes Ohm -> Zod: Purple
* †Exceptional and elite sets: Green
* †Exceptional and elite uniques: Gold
* †Elite rares: Yellow
* †Charms and jewels: Blue
* †Certain socketables: White/Grey

Please let me know if I've missed any items that shouldn't be hidden or some that should be. In any case, I have written my configuration so that it should be quite easy to add in any exceptions you desire.

HUGE thanks to underbent for his consistent updates to BH for slashdiablo, and for his wiki pages on how to configure BH. Check them out and customize it to whatever you want.

Modify it to your hearts content, everyone has their own personal preferences and won't like everything in these configs. Have a read of underbent's Item Display wiki if you're unsure of how. 

**MODIFYING**

Want runes to show up as orange on the minimap for Lem+ instead of their indicator colour?

Change (210-212, Lite 182-184):

    ItemDisplay[RUNE<20]: %GRAY%0 %ORANGE%%RUNENAME% Rune (%RUNENUM%)
    ItemDisplay[RUNE>27]: %PURPLE%0%MAP% %ORANGE%%RUNENAME% Rune (%RUNENUM%)
    ItemDisplay[RUNE>19]: %RED%0%MAP% %ORANGE%%RUNENAME% Rune (%RUNENUM%)

To:

    ItemDisplay[RUNE<20]: %GRAY%0 %ORANGE%%RUNENAME% Rune (%RUNENUM%)
    ItemDisplay[RUNE>27]: %PURPLE%0 %ORANGE%%RUNENAME% Rune (%RUNENUM%)%MAP%
    ItemDisplay[RUNE>19]: %RED%0 %ORANGE%%RUNENAME% Rune (%RUNENUM%)%MAP%

Want gems to still display their type (i.e. Flawless Amethyst instead of Flawless)? You will have to go through an edit each gem line. Here's an example for changing amethysts. 

Change (156-161, Lite 128-133):

    // Amethysts
    ItemDisplay[gcv]: %PURPLE%o %WHITE%Chipped
    ItemDisplay[gfv]: %PURPLE%o %WHITE%Flawed
    ItemDisplay[gsv]: %PURPLE%o %WHITE%Normal
    ItemDisplay[gzv]: %PURPLE%o %WHITE%Flawless
    ItemDisplay[gpv]: %PURPLE%o %WHITE%Perfect

To:

    // Amethysts
    ItemDisplay[gcv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gfv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gsv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gzv]: %PURPLE%o %WHITE%%NAME%
    ItemDisplay[gpv]: %PURPLE%o %WHITE%%NAME%

Pit of a pain in the ass, yes, but to keep the colour coded indicator it must (_I think_) be done this way. Alternatively, you can remove the entire gem section to remove colour coding.

**INSTALLING**

Seeing as there are now multiple revisions (and will be in the future), I am just going to put up pastebins for each BH.cfg, instead of bulkily posting the code here. Just overwrite your current BH.cfg (or if you know what you are doing, paste the appropriate sections and modify it to your liking).

**NEWEST**

0.1.5:

[Revision 5.0](http://pastebin.com/HbpY8wLK)

Old

0.1.4:

[Revision 4.0](http://pastebin.com/bPwSTV8X)

[Lite Revision 2.0](http://pastebin.com/v9XKr97S)

[Revision 3.4](http://pastebin.com/y8q9uxPV)

[Revision 2](http://pastebin.com/fitMX8Nx)

[Lite Revision 1](http://pastebin.com/2aWPUCB1)