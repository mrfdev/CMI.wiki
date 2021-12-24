# CMI Worth file

This wiki page explains the various worth files on this repository. 

## 1MB Worth.yml

This one is the one I use live on my 1MB survival server. I can't say it's well balanced, we're always making changes.
- [worth.yml](https://github.com/mrfdev/CMI/blob/master/live-1mb-3.0.0-mc-1.18.1/plugins/CMI/worth.yml)

## 1.18.1 Worth.yml

This is what I use as a tool. Do not use this on a live server. It's meant to `diff` against your existing worth files to find out what you're missing. 
List of ALL 1.18.1 [Spigot API material names](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html), this does not include unobtainable ones such as `AIR` and `LEGACY_` (we will list what is excluded). The default $value is set to 0.01.
- [worth_1.18.1.yml](https://github.com/mrfdev/CMI/blob/master/Resources/Alternatives/worth_1.18.1.yml)


## Items that definitely shouldn't included (and aren't on the 1.16 worth list)
These are not obtainable as items
*  BUBBLE_COLUMN
*  LEGACY_*
*  WATER
*  END_PORTAL
*  LAVA
*  NETHER_PORTAL
*  *AIR
*  *_WALL_SIGN
*  *_wall_torch
*  *_wall_fans
*  *_wall_banner
*  *_wall_skull
*  *_wall_head
*  MOVING_PISTON
*  PISTON_HEAD
*  SOUL_FIRE
*  FIRE
*  JIGSAW


## Items that probably shouldn't included (but are on this 1.16 worth list)
These are not obtainable as items
*  \*COMMAND* block related items
*  DEBUG_STICK
*  KNOWLEDGE_BOOK
*  \*STRUCTURE* block related items
*  END\_PORTAL_FRAME
*  BARRIER
*  BEDROCK