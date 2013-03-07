This is the custom BH item display configuration I have been using for the new ladder. Some of you may think you already have your hands on it, but this one is the newest revision and has fixed a few problems. 

Well, what does it do?

It isn't _drastically_ different to the vanilla BH configuration, but here are the main changes, ones which are aimed at reducing clutter and making it easier to see valuable items:

* All potions are coloured, have had their names shortened and are prefixed by three green tildes
* Potions appear as 'H1', 'M2', 'R1', 'H4', 'M5' etc. depending on their quality 
* As examples: Super Healing Potions appear as a red H5 and Full Rejuvenation Potions appear as a purple R2
* Scroll names have also been shortened and prefixed by tildes.
* All gems are shown in orange text
* All runes are shown in purple text
* All runes above Lem (inclusive) appear on the minimap as a purple square
* All rare items appear on the minimap as a yellow square
* All set items appear on the minimap as a green square
* All unique items appear on the minimap as a gold square
* All charms and jewels appear on the minimap as a blue square
* Charms and jewels have their ILVL's shown in white text for better visibility
* Minor aesthetic changes in regards to ILVL and rune number placement
* Removal of the following clutter items: Keys, Arrows, Bolts, Antidote Potion, Thawing Potion, Stamina Potion, Strangling Gas Potion, Rancid Gas Potion, Choking Gas Potion, Fulminating Potion, Oil Potion, Exploding Potion. Please note you can still purchase and use all of these items if you wish (there will just be no text where their name usually is)
* Removal of ALMOST ALL* inferior, normal and magic types of Normal and Exceptional items*

\*The following Normal and Exceptional items are still shown:
* Common runeword bases: Broad Sword, Crystal Sword, Flail, Mage Plate
* Good vendor trash: Magical Wands, Staves and Orbs 
* Rares, sets and uniques

Please let me know if I've missed any items that shouldn't be hidden or some that should be. In any case, I have written my configuration so that it should be quite easy to add in any exceptions you desire.

HUGE thanks to underbent for his consistent updates to BH for slashdiablo, and for his wiki pages on how to configure BH. Check them out and customize it to whatever you want.

_Fog, why do you write your code so scrappy and bloated? Most of this crap can be condensed into a few lines!!! Where's the elegance???_

I tried to make it easy to identify what items are being hidden and to introduce your own exceptions. Also, I'm a physics student, not a programmer, when I write code all I care about is that it works. Maybe one day I'll condense it town into things like 

    ItemDisplay[NORM NMAG !bsd !crs]:
    ItemDisplay[NORM MAG !WP11 !WP12 !CL6]: 

To use this config, simply copy and paste the big code block at the bottom of this page into your BH.cfg, overwriting everything below the line:

    Token DB:		tokens.db

Alternatively, I've also put up a pastebin of my entire BH.cfg so you can just overwrite your current file. (Here: http://pastebin.com/1fBee970 ) 

    // Fog's Custom Config (Revision 2) for BH v0.1.4
    // Shoutout to underbent for updates of BH and a great wiki
    
    // Item Display Configuration
    Advanced Item Display:	True, None
    
    // Ignore 'junk' (Miscellaneous potions, quivers, etc.), potion and scroll renaming
    
    ItemDisplay[tsc]: %GREEN%~~~%WHITE%TP
    ItemDisplay[isc]: %GREEN%~~~%WHITE%ID
    ItemDisplay[vps]:
    ItemDisplay[yps]:
    ItemDisplay[wms]:
    ItemDisplay[gps]:
    ItemDisplay[ops]:
    ItemDisplay[gpm]:
    ItemDisplay[opm]:
    ItemDisplay[gpl]:
    ItemDisplay[opl]:
    ItemDisplay[hp1]: %GREEN%~~~%RED%H1
    ItemDisplay[hp2]: %GREEN%~~~%RED%H2
    ItemDisplay[hp3]: %GREEN%~~~%RED%H3
    ItemDisplay[hp4]: %GREEN%~~~%RED%H4
    ItemDisplay[hp5]: %GREEN%~~~%RED%H5
    ItemDisplay[mp1]: %GREEN%~~~%BLUE%M1
    ItemDisplay[mp2]: %GREEN%~~~%BLUE%M2
    ItemDisplay[mp3]: %GREEN%~~~%BLUE%M3
    ItemDisplay[mp4]: %GREEN%~~~%BLUE%M4
    ItemDisplay[mp5]: %GREEN%~~~%BLUE%M5
    ItemDisplay[rvs]: %GREEN%~~~%PURPLE%R1
    ItemDisplay[rvl]: %GREEN%~~~%PURPLE%R2
    ItemDisplay[aqv]:
    ItemDisplay[cqv]:
    ItemDisplay[key]:

    // Ignore ALMOST ALL inferior, white and magic Normal and Exceptional items
    // Exceptions:
    // Flail, Crystal Sword, Broad Sword, Mage Plate (primarily for runeword visibility)
    // Magical Wands, Staves and Orbs (nice vendor trash)

    ItemDisplay[INF]:
    ItemDisplay[WP1 NORM NMAG]:
    ItemDisplay[WP2 !fla NORM NMAG]:
    ItemDisplay[WP3 !bsd !crs NORM NMAG]:
    ItemDisplay[WP4 NORM NMAG]:
    ItemDisplay[WP5 NORM NMAG]:
    ItemDisplay[WP6 NORM NMAG]:
    ItemDisplay[WP7 NORM NMAG]:
    ItemDisplay[WP8 NORM NMAG]:
    ItemDisplay[WP9 NORM NMAG]:
    ItemDisplay[WP10 NORM NMAG]:
    ItemDisplay[WP11 NORM NMAG]:
    ItemDisplay[WP12 NORM NMAG]:
    ItemDisplay[WP13 NORM NMAG]:
    ItemDisplay[CL1 NORM NMAG]:
    ItemDisplay[CL2 NORM NMAG]:
    ItemDisplay[CL3 NORM NMAG]:
    ItemDisplay[CL4 NORM NMAG]:
    ItemDisplay[CL5 NORM NMAG]:
    ItemDisplay[CL6 NORM NMAG]:
    ItemDisplay[CL7 NORM NMAG]:
    ItemDisplay[EQ1 NORM NMAG]:
    ItemDisplay[EQ2 NORM NMAG]:
    ItemDisplay[EQ3 NORM NMAG]:
    ItemDisplay[EQ4 NORM NMAG]:
    ItemDisplay[EQ5 NORM NMAG]:
    ItemDisplay[EQ6 NORM NMAG]:

    ItemDisplay[WP1 EXC NMAG]:
    ItemDisplay[WP2 EXC NMAG]:
    ItemDisplay[WP3 EXC NMAG]:
    ItemDisplay[WP4 EXC NMAG]:
    ItemDisplay[WP5 EXC NMAG]:
    ItemDisplay[WP6 EXC NMAG]:
    ItemDisplay[WP7 EXC NMAG]:
    ItemDisplay[WP8 EXC NMAG]:
    ItemDisplay[WP9 EXC NMAG]:
    ItemDisplay[WP10 EXC NMAG]:
    ItemDisplay[WP11 EXC NMAG]:
    ItemDisplay[WP12 EXC NMAG]:
    ItemDisplay[WP13 EXC NMAG]:
    ItemDisplay[CL1 EXC NMAG]:
    ItemDisplay[CL2 EXC NMAG]:
    ItemDisplay[CL3 EXC NMAG]:
    ItemDisplay[CL4 EXC NMAG]:
    ItemDisplay[CL5 EXC NMAG]:
    ItemDisplay[CL6 EXC NMAG]:
    ItemDisplay[CL7 EXC NMAG]:
    ItemDisplay[EQ1 EXC NMAG]:
    ItemDisplay[EQ2 !xtp EXC NMAG]:
    ItemDisplay[EQ3 EXC NMAG]:
    ItemDisplay[EQ4 EXC NMAG]:
    ItemDisplay[EQ5 EXC NMAG]:
    ItemDisplay[EQ6 EXC NMAG]:

    ItemDisplay[WP1 NORM MAG]:
    ItemDisplay[WP2 NORM MAG]:
    ItemDisplay[WP3 NORM MAG]:
    ItemDisplay[WP4 NORM MAG]:
    ItemDisplay[WP5 NORM MAG]:
    ItemDisplay[WP6 NORM MAG]:
    ItemDisplay[WP7 NORM MAG]:
    ItemDisplay[WP8 NORM MAG]:
    ItemDisplay[WP9 NORM MAG]:
    ItemDisplay[WP10 NORM MAG]:
    //ItemDisplay[WP11 NORM MAG]:
    //ItemDisplay[WP12 NORM MAG]:
    ItemDisplay[WP13 NORM MAG]:
    ItemDisplay[CL1 NORM MAG]:
    ItemDisplay[CL2 NORM MAG]:
    ItemDisplay[CL3 NORM MAG]:
    ItemDisplay[CL4 NORM MAG]:
    ItemDisplay[CL5 NORM MAG]:
    ItemDisplay[CL6 NORM MAG]:
    ItemDisplay[CL7 NORM MAG]:
    ItemDisplay[EQ1 NORM MAG]:
    ItemDisplay[EQ2 NORM MAG]:
    ItemDisplay[EQ3 NORM MAG]:
    ItemDisplay[EQ4 NORM MAG]:
    ItemDisplay[EQ5 NORM MAG]:
    ItemDisplay[EQ6 NORM MAG]:

    ItemDisplay[WP1 EXC MAG]:
    ItemDisplay[WP2 EXC MAG]:
    ItemDisplay[WP3 EXC MAG]:
    ItemDisplay[WP4 EXC MAG]:
    ItemDisplay[WP5 EXC MAG]:
    ItemDisplay[WP6 EXC MAG]:
    ItemDisplay[WP7 EXC MAG]:
    ItemDisplay[WP8 EXC MAG]:
    ItemDisplay[WP9 EXC MAG]:
    ItemDisplay[WP10 EXC MAG]:
    //ItemDisplay[WP11 EXC MAG]:
    //ItemDisplay[WP12 EXC MAG]:
    ItemDisplay[WP13 EXC MAG]:
    ItemDisplay[CL1 EXC MAG]:
    ItemDisplay[CL2 EXC MAG]:
    ItemDisplay[CL3 EXC MAG]:
    ItemDisplay[CL4 EXC MAG]:
    ItemDisplay[CL5 EXC MAG]:
    //ItemDisplay[CL6 EXC MAG]:
    ItemDisplay[CL7 EXC MAG]:
    ItemDisplay[EQ1 EXC MAG]:
    ItemDisplay[EQ2 EXC MAG]:
    ItemDisplay[EQ3 EXC MAG]:
    ItemDisplay[EQ4 EXC MAG]:
    ItemDisplay[EQ5 EXC MAG]:
    ItemDisplay[EQ6 EXC MAG]:

    // Show all gems as orange

    ItemDisplay[GEM>0]: %ORANGE%%NAME%

    // Show all runes as purple and display Lem+ on the map
    
    ItemDisplay[RUNE<20]: %PURPLE%%RUNENAME% Rune (%RUNENUM%)
    ItemDisplay[RUNE>19]: %PURPLE%%RUNENAME% Rune (%RUNENUM%)%MAP%
    
    // Display rares, sets and uniques on the map
    
    ItemDisplay[UNI]: %NAME%%GOLD%%MAP%%CONTINUE%
    ItemDisplay[SET]: %NAME%%GREEN%%MAP%%CONTINUE%
    ItemDisplay[RARE]: %NAME%%YELLOW%%MAP%%CONTINUE%

    // Display charms and jewels on the map 

    ItemDisplay[cm1]: %NAME%%WHITE% [L%ILVL%]%BLUE%%MAP%
    ItemDisplay[cm2]: %NAME%%WHITE% [L%ILVL%]%BLUE%%MAP%
    ItemDisplay[cm3]: %NAME%%WHITE% [L%ILVL%]%BLUE%%MAP%
    ItemDisplay[jew]: %NAME%%WHITE% [L%ILVL%]%BLUE%%MAP%
    
    // Add ethereality, sockets, ilvl to the name

    ItemDisplay[ETH]: Eth %NAME%%CONTINUE%
    ItemDisplay[SOCK>0]: %NAME% (%SOCKETS%)%CONTINUE%
    ItemDisplay[]: %NAME% [L%ILVL%]%CONTINUE%