**Contents:**
* [Player Flags (Normal)](#normal-player-flags-true--false)
* [Admin Flags](#admin-flags)
* [Global Flags (World Flags)](#global-flags)
* [Change Sign Flags](#change-sign-flags)
* [Set default flag values](#set-default-flag-values)
* [Set admin flags as Player flags](#set-admin-flags-as-player-flags)

The brackets represents command arguments. Remove the brackets for commands!

*** ***

All normal player flags are boolean and dont need a value, but can be used true or false. You can find the default flags for new regions on configuration file.  
Your players can use a visual gui to change and see easly flag management, and see a extended description for each flag:  
![ResProtect Flags GUI](http://i.gyazo.com/799f7170707b843ad60fd8d8af7a0010.png)

New design:  
![](http://i.imgur.com/0uEb07h.png)  

To use this gui the command is **/rp flag** and work only inside region. The player already have the permissions to use this command by default but if you need, you can deny the permission **redprotect.own.panel**.  

If you are admin, or have the permission **redprotect.gui.edit** you can change the position of items and separators on Gui using the command **/rp flag gui-edit [lines-to-add]**.  

Theres 3 types of flags with Redprotect: NORMAL, ADMIN and GLOBAL.  

*** ***
# Normal Player Flags (true & false):
- The permissions for this flags is garanted for all players by default.  
- The default values for this flags in on configuration file.  

### **build:**
> Allow non members of a region to place and remove blocks. _This does not override other flags._

### **pvp:**
> Deny damage from other players inside regions, including damage from bows and fishing rods. _This flag can be removed as Admin Flag, to allow other plugins define the pvp in regions, like PvP Diff Timer._

### **chest:**
> Deny access to chests for non members of a region. Includes protection for all containers except ender chests.

### **ender-chest:**
> Deny access to ender chests for non members of a region.

### **lever:**
> Deny use of levers for non members of a region.

### **button:**
> Deny use of Wood and Stone Buttons for non members of a region.

### **door:**
> Deny open/close all doors in a region for non members of a region. Include trapdoors and all fences gates types.

### **spawn-monsters:**
> Deny Monsters spawning in a protected region. Include Monsters Spawners.

### **spawn-animals:**
> Deny anima spawning in a protected region. Include Animals Spawners.

### **passives:**
> Deny interact, damage or mount on passive mobs in a region from non members.

### **flow:**
> Deny Water and Lava flows in a region. Include protection for child regions, where flow from child region dont overlaps master regions.

### **fire:**
> Deny fire spread, fire and explosions damage for all blocks in a region.

### **minecart:**
> Allow non members to place and break Minecart/Boats on region.

### **allow-home:**
> Allow non members use the command /sethome and teleport to region using /home.

### **allow-magiccarpet:**
> Allow non members to walk with MagicCarpets inside a region.

### **smart-door:**
> Allow players with door or build permissions to open iron doors/trapdoors without redstone, and open all types of doors as double doors.

### **use-potions:**
> Allow usage of potions and splash potin on region.

### **mob-loot:**
> Allow mobs to loot block inside regions.

### **flow-damage:**
> Allow liquids to damage blocks on flow.

### **iceform-player:**
> Allow ice form by players using frost walk enchant.

### **iceform-world:**
> Allow ice form by entitys like SnowMan.

### **allow-fly:**
> If set to false, disable the fly of player on region, and allow again on exit the region.

### **teleport:**
> Allow/Deny player to use enderpearls and chorus fruits in a region.

### **clan:**
> Add or Remove all members of a clan on region as member. Only the clan leader can view and use this flag. Requires SimpleClans.

### **can-grow:**
> Change if farms inside this region can grow or not.

### **allow-spawners:**
> Allow non members of a region to place or remove Spanwers(If allowed by plug-ins. This will not force to drop the spawners).

### **leaves-decay:**
> Change if leaves will decay or not inside regions.

### **allow-effects:**
> Allow player to have effects (by potion or region effects) inside regions. Any potion effects will be removed if **false**.


*** ***
# Admin Flags:
For players with the permission **redprotect.admin.flag.(flagname)**.  
Players with admin permissions already have all flag permissions.  
You can make all admin flags available to normal player flags, only remove"admin" from admin permission like  **redprotect.flag.(flagname)**.  


> **Some flags based on commands or enter/leave actions can be bypassed with permissions. OPs will bypass this flags by default. Bypass permissions its the same flag permissions, with `.bypass` at the end of permission.**  


Any of this flags can be removed using **/rp flag (flag-name) remove**.  
_For some flags you can use {player} and {region} to use region name and player name on commands._

### **player-enter-command:**  
> Execute a command as player when a player enter in a Region.  
> **Usage:** /rp flag player-enter-command [cmd1], [cmd2], ...  
> **Example:** /rp flag player-enter-command g I in on region {region}, say Other command line, ...  
> **Permission:** redprotect.admin.flag.player-enter-command

### **player-exit-command:**  
> Execute a command as player when a player exit a Region.  
> **Usage:** /rp flag player-exit-command [cmd1], [cmd2], ...  
> **Example:** /rp flag player-exit-command g I leaving the region {region}, say Other command line, ...  
> **Permission:** redprotect.admin.flag.player-exit-command

### **server-enter-command:**
> Execute a command as console when a player enter in a Region.  
> **Usage:** /rp flag server-enter-command [cmd1], [cmd2], ...  
> **Example:** /rp flag server-enter-command say The player {player} is in region {region}, say Other command line, ...  
> **Permission:** redprotect.admin.flag.server-enter-command

### **server-exit-command:**
> Execute a command as console when a player exit a Region.  
> **Usage:** /rp flag server-exit-command [cmd1], [cmd2], ...  
> **Example:** /rp flag server-exit-command say The player {player} leave the region {region}, say Other command line, ...  
> **Permission:** redprotect.admin.flag.server-exit-command

### **invincible:**
> Allow players, mobs and villagers to be invincibles on Region.  
> **Usage:** /rp flag invincible [true/false]  
> **Permission:** redprotect.admin.flag.invincible

### **minefarm:**
> Allow players to break all types of blocks ores and only ores.  
> **Usage:** /rp flag minefarm [true/false]  
> **Permission:** redprotect.admin.flag.minefarm

### **treefarm:**
> Allow players to break all types of block trees and only trees.  
> **Usage:** /rp flag treefarm [true/false]  
> **Permission:** redprotect.admin.flag.treefarm

### **effetcs:**
> Allow player inside this regions to have effects when enter the region. On exit clear the effect. The list of effects is [Here!](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html).   
> **Usage:** /rp flag effects [EFFECT1] [AMPLIFFIER], [EFFECT2] [AMPLIFFIER], ...  
> **Permission:** redprotect.admin.flag.effects

### **sign:**
> To be compatible with other plugins sings and deny bugs like xp sign banks. If you use CHestShop on your server, set the flag in this region to true.  
> **Usage:** /rp flag sign [true/false]  
> **Permission:** redprotect.admin.flag.sign

### **enter:**
> Allow/Deny non members to enter in a region. Players with permission "**redprotect.region-enter.(regionName)**" can enter in this region without member or admin ranks.  
> **Usage:** /rp flag enter [true/false]  
> **Permission:** redprotect.admin.flag.enter  
> **Permission to enter on region:** redprotect.region-enter.[region-name]

### **exit:**
> Allow/Deny non members to exit the region. Players with permission "**redprotect.region-exit.(regionName)**" can exit the region without member or admin ranks.  
> **Usage:** /rp flag exit [true/false]  
> **Permission:** redprotect.admin.flag.exit  
> **Permission to enter on region:** redprotect.region-exit.[region-name]

### **up-skills:**
> Allow/Deny leveling and skill abillity usage in a region.  
> **Usage:** /rp flag up-skills [true/false]  
> **Permission:** redprotect.admin.flag.up-skills

### **can-back:**
> To deny player use /back when die or exit a region by teleport and dont back to region with this region, good for games.  
> **Usage:** /rp flag can-back [true/false]  
> **Permission:** redprotect.admin.flag.can-back

### **pvparena:**
> Specify if a region is a PvP Arena and deny player with /pvp off enter on this region. PvPManager plugin required.  
> **Usage:** /rp flag pvparena [true/false]  
> **Permission:** redprotect.admin.flag.pvparena

### **allow-mod:**
> This flag is false by default, not allowing interaction with mod itens inside regions. You need to enable only for public machines like spawn, public room, and other public locations. This flag only take effect on Cauldron with mod machines.  
> **Usage:** /rp flag allow-mod [true/false]  
> **Permission:** redprotect.admin.flag.allow-mod

### **deny-enter-items:**
> To deny players with specific itens and armors on inventory to enter on regions.  
> **Usage:** /rp flag deny-enter-items [item1], [item2], ...  
> **Permission:** redprotect.admin.flag.deny-enter-items

### **allow-enter-items** 
> To allow players with only specific itens on inventory to enter on regions, other itens on inventory will not allow to enter on region with this flag, including armor.  
> **Usage:** /rp flag allow-enter-items [item1], [item2], ...  
> **Permission:** redprotect.admin.flag.allow-enter-items

### **allow-create-portal** 
> This flag deny/allow creation of portals in player regions. This flag deny portal creation if the player is teleporting from nether>overworld too.  
> **Usage:** /rp flag allow-create-portal [true/false]  
> **Permission:** redprotect.admin.flag.allow-create-portal

### **portal-enter** 
> Deny/allow player to enter on portal.  
> **Usage:** /rp flag portal-enter [true/false]  
> **Permission:** redprotect.admin.flag.portal-enter

### **portal-exit** 
> Deny/allow player to across between portal if the region in other side of portal have this flag.  
> **Usage:** /rp flag portal-exit [true/false]  
> **Permission:** redprotect.admin.flag.portal-exit

### **allow-cmds** 
> This flags work like a WHITELIST and allow only the commands and argumments listed on this flags(excluding "/rp"). Using argumments will only check if the command has the argumment, if not the command will run normally.  
> **Usage:** /rp flag allow-cmds cmd:[cmd1] arg:[argumment], cmd:[cmd2] arg:[argumment], ...  
> **Permission:** redprotect.admin.flag.allow-cmds

### **deny-cmds** 
> This flag work like a blacklist and deny only specified commands and argumments on this flag and allow all other commands. Using argumments will only check if the command has the argumment, if not the command will run normally.  
> **Usage:** /rp flag deny-cmds cmd:[cmd1] arg:[argumment], cmd:[cmd2] arg:[argumment], ...  
> **Permission:** redprotect.admin.flag.deny-cmds

### **allow-place:**
> Allow non members to place specific blocks on region. Maybe you need to use Entity Type because entity blocks like itemframes and armor stands. See the block material [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) and entity types [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).  
> **Usage:** /rp flag allow-place [BLOCK_TYPE1/ENTITY_TYPE1], [BLOCK_TYPE2/ENTITY_TYPE2], ...  
> **Permission:** redprotect.admin.flag.allow-place

### **allow-break:**
> Allow non members to break specific blocks on region. Maybe you need to use Entity Type because entity blocks like itemframes and armor stands. See the block material [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) and entity types [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).  
> **Usage:** /rp flag allow-break [BLOCK_MATERIAL1/ENTITY_TYPE1], [BLOCK_MATERIAL2/ENTITY_TYPE2], ...  
> **Permission:** redprotect.admin.flag.allow-break

### **can-pet:**
> Deny (and despawn) [My Pets](https://www.spigotmc.org/resources/mypet-premium.17566/) to be spawned inside regions with this flag on false.  
> **Usage:** /rp flag can-pet [true/false]  
> **Permission:** redprotect.admin.flag.can-pet

### **can-projectiles:**
> Deny any type of projectiles to be lanched on this region.  
> **Usage:** /rp flag can-projectiles [true/false]  
> **Permission:** redprotect.admin.flag.can-projectiles

### **mob-loot:**
> Deny any type of grief by monsters, like Enderman and Wither Skull.  
> **Usage:** /rp flag mob-loot [true/false]  
> **Permission:** redprotect.admin.flag.mob-loot

### **can-hunger:**
> Set to false to deny players hunger up, or down.  
> **Usage:** /rp flag can-hunger [true/false]  
> **Permission:** redprotect.admin.flag.can-hunger

### **player-damage:**
> Set to false to deny any type of damage to players.  
> **Usage:** /rp flag player-damage [true/false]  
> **Permission:** redprotect.admin.flag.player-damage

### **forcefly:**
> Force fly in any gamemode on regions with this flag.  
> **Usage:** /rp flag forcefly [true/false]  
> **Permission:** redprotect.admin.flag.forcefly

### **gamemode:**
> Set the gamemode of player on enter region, and back to default gamemode of world on exit.  
> **Usage:** /rp flag gamemode [true/false]  
> **Permission:** redprotect.admin.flag.gamemode

### **forcepvp:**
> If set on region, force the pvp player based on true/false stato of flag. Require PvPManager plugin.  
> **Usage:** /rp flag forcepvp [true/false]  
> **Permission:** redprotect.admin.flag.forcepvp

### **view-distance:**
> To allow set player view distance per region. Requires latest paperclip.jar.  
> **Usage:** /rp flag view-distance [true/false]  
> **Permission:** redprotect.admin.flag.view-distance

### **can-pickup:**
> Set if players can pickup itens inside a region.  
> **Usage:** /rp flag can-pickup [true/false]  
> **Permission:** redprotect.admin.flag.can-pickup

### **can-drop:**
> Set if Player can drop itens inside a region.  
> **Usage:** /rp flag can-drop [true/false]  
> **Permission:** redprotect.admin.flag.can-drop

### **keep-inventory:**
> Keep the Player inventory on region.  
> **Usage:** /rp flag keep-inventory [true/false]  
> **Permission:** redprotect.admin.flag.keep-inventory

### **keep-levels:**
> Keep the Player levels on region.  
> **Usage:** /rp flag keep-levels [true/false]  
> **Permission:** redprotect.admin.flag.keep-levels

### **cmd-onhealth:**
> Execute the commands defined on this flag if the player has health equals or lower than defined on flag.  
> **Usage:** /rp flag cmd-onhealth health:[0-20] cmd:[cmd1],health:[0-20] cmd:[cmd2], ...  
> **Permission:** redprotect.admin.flag.cmd-onhealth

### **can-death:**
> Deny player death if the health is equals to 1. The player still getting damage ulteil reach 1 of health(diferent to flag "Invincible").  
> **Usage:** /rp flag can-death [true/false]  
> **Permission:** redprotect.admin.flag.can-death  

### **max-players:**
> Will allow players to enter in this region until the total of players inside dont reach the max-players set in this flag. Region members will bypass this flag, but will kick a random non member of region.  
> **Usage:** /rp flag max-players [positive number]  
> **Permission:** redprotect.admin.flag.max-players

### **cropsfarm:**
> Allow player to break all types of crops and suggar cane farms.  
> **Usage:** /rp flag cropsfarm [true/false]  
> **Permission:** redprotect.admin.flag.cropsfarm

### **spawn-wither:**
> Allow player to spawn a wither using blocks.  
> **Usage:** /rp flag spawn-wither [true/false]  
> **Permission:** redprotect.admin.flag.spawn-wither

### **dynmap:** (bukkit/spigot only)
> Allow player hide or show your region on dynmap.  
> **Usage:** /rp flag dynmap [true/false]  
> **Permission:** redprotect.admin.flag.dynmap 

### **particles:**
> Allow spawn particles inside all region area. You can set ammount as `1-10` and will not low server tps or client fps.  
> **Usage:** /rp flag particles [type name] [amount] [offsetx] [offsety] [offsetz] [velocity]  
> **Permission:** redprotect.admin.flag.particles 

*** ***
# Global Flags:
Global flags is only active if theres no regions on player location. This flags is located on file "**globalflags.yml**" in plugins/RedProtect folder and can changed only by this file, then use **/rp reload** after changes. For global flags, the player will not receive any messsage and notification about this flags. 

### **build:**
> Allow player to build in this world;

### **pvp:**
> Allow pvp in this world;

### **entity-block-damage:**
> Deny explosive entities to damage blocks in this world;

### **explosion-block-damage:**
> Deny tnt to damage blocks in this world;

### **fire-block-damage:**
> Deny fire damage blocks in this world;

### **fire-spread:**
> Deny fire spread in this world;

### **player-hurt-monsters:**
> Deny player to hurt monsters in this world;

### **player-hurt-passives:**
> Deny player to hurt animals in this world;

### **spawn-monsters:**
> Deny spawn of monsters in this world;

### **spawn-animals:**
> Deny spawn of animals in this world;

### **remove-entities-not-allowed-to-spawn:**
> Remove entities on chunk load if the flag spawn-animals/monsters is true. *Remove only where no regions claimed;

### **deny-item-usage:**
> Deny player to use items from list in this world;

### **allow-elytra:**
> Allow/Deny player to equip the elytra. You can configure the elytra boost too;

### **iceform-by:**
> Allow/Deny ice form by player/entity on world;

### **player-velocity:**
> Sets the player walk and fly speed for world;

### **if-interact-false:**
> Allow players interact to specific blocks/entities if the flag interact is false;

### **on-enter-cmds:**
> Execute commands on player enter on world;

### **on-exit-cmds:**
> Execute commands on player exit the world;

### **command-ranges:**
> Deny players to use commands out of min y and max y. Add as many commands you want with miny, maxy and message values;  

### **liquid-flow:**
> Allow/deny liquid to flow. 

### **allow-changes-of|water-flow|lava-flow|leaves-decay|flow-damage:**
> Allow/deny fluids or fisics change/damage the world.  

### **invincible:**
> Set if players and passive mobs can death or get damage on wilderness.   

### **player-canpickup:**
> Set if players can pickup itens in wilderness.   

### **player-candrop:**
> Set if players can drop itens in wilderness.  


Looking into **plugin.yml** inside RedProtect.jar, on **redprotect.flags.all** you can see all player and admin flags permissions to use.

[Click here to acess the plugin.yml now!](https://github.com/FabioZumbi12/RedProtect/blob/master/src/main/resources/plugin.yml#L43)

*** ***
# Change Sign Flags
Your player can change the flag value using signs, instead of **GUI** and **/rp flag [flag]** command.
Put a sign inside RedProtect region to use the sign flags.

Put **[flag]** on first line, and the **flag name** on second line. The other line will be completed on place the sign:
![flag sign](http://image.prntscr.com/image/2f12a6fd615a4e2198f8034e26934cbb.png)

If you rename the region, you need to place the sign again. if you change the flag using GUI or command, this will update the sign at the same time.

*** ***
# Set default flag values:
You can set the default values for new region created by player adding the flag values on **config.yml** file.
Add the flag like the other flags already on config file and NEVER remove default values of the player flags, only remove and add for admin flags added by you.

See where add your default values [HERE!](https://github.com/FabioZumbi12/RedProtect/blob/master/src/main/resources/config.yml#L179)

*** ***
# Set admin flags as Player flags:
If you give permissions for admin flags and want your players to access this flags using the flag GUI (/rp flag) or command flags, you can add the flag to the **enabled-flags** list on **config.yml** and adding a default flag value. The Player flags support true/false flags and will trown errors if you add admin flags where not accept true/false values.

Dont forget to give the flag permission to your players or groups. The permission is something like **redprotect.flag.[flag-name]**

See the line where you can add the flags to access from flag GUI and flag commands [HERE!](https://github.com/FabioZumbi12/RedProtect/blob/master/RedProtect-Spigot/src/main/resources/config.yml#L230)