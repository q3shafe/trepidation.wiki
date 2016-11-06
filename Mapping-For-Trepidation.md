

While there is a planned EF Compatibility layer so that EF Maps will run on it as well as Quake 3 maps it has yet to be implemented. For the best luck as far as mapping for Trepidation is to use GtkRadiant or Q3Radiant, Since the game will eventually run any EF map and any Q3 map.. EF Radiant, GtkRadiant or Q3Radiant will suffice… At the moment only q3 maps will spawn weapons/ammo/etc.. (so Q3Radiant might be better in the beginning, but then again… it’s only the weapons and pickups that wont spawn right.. so your choice).

SkareKrow has put together a kit to aid in mapping for Trepidation with Q3 Radiant. You can get that here: [trepradiant.rar](http://trepidation.n5net.com/dls/trepradiant.rar). There are several threads in our forums as far as using this file. [Check them out.](http://trepidation.n5net.com/forum/index.php?board=4.0).

We’ll eventually have to recompile GtkRadiant itself with some new tools for the vehichles and whatever weapons we come up with…

The biggest challenge the mappers are having at the moment is all of the textures have to be original or fall under the GPL or equivilant license..

The current development build has a lot of textures in the zpakX-openmedia.pk3 which are all gpl. And of course anything in any Trep original map.

**MAPPING: LADDERS**

Trepidation offers Ladder support that the original Quake3 code lacked. Map designers should make a box around your ladders. This box should be given a texture of “common/ladderclip”. Make the box a lot smaller than you would in EF.

**MAPPING: LIQUID, LAVA, AND FOG.**

textures/liquids/pool2
textures/liquids/lavafloor
textures/liquids/kc_fogcloud3

Only one is water, the other too are (obviously) lava and fog. So far I’ve got them all at least scrolling correctly and bobbing up and down, but I can’t get the transparancy to work for the water yet. I’ll keep working on it. I’ll try to upload a pk3 with the new shader later tonight if I’ve got time.

**MAPPING: WEAPONS**

At this time, the new weapons do not have corresponding entities in Trepidation, they use the standard quake 3 weapon names. Here are the replacements:

Flame Thrower – Lightning Gun
Singularity Cannon – Rocket Launcher
Gauss Rifle – Rail Gun

**MAPPING: BREAKABLE ITEMS**
Mappers need to first, make it a func_door(anything will do) then press “n” and change the func_door to func_breakable, or optionally edit the “entities.def” file and add in func_breakable, so you can just select it from the normal drop down list in Q3Radiant. They also need to set the life of the glass by pressing “n” while selecting the entity and in the key box type in “health” and in the value box type in whatever NUMBER of life it should have. If you dont it defaults to 5 life.

Your mapper needs to add the ifx.shader into their base/scripts directory

You will want he/she to edit the shaderlist.txt in their base/scripts directory and add at the VERY bottom ifx

Your mapper needs to have done that so upon compile it does the lightmap and everything correctly.

