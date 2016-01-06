**Here's the configuration file, explained node by node.  
The original file you can find here: https://github.com/FabioZumbi12/RedProtect/blob/master/src/main/resources/config.yml**

###Dont touch
>**config-version: 6.3**

###Show debug messages 
>**debug-messages: false** - _Will show debug messages for all player actions with RedProtect._  

###Language Option
>**language:  EN-US** - _Let yoy define the language file to use separated, and automatically load embed language file (if exists)_  

###Database type  
>**file-type: yml** - _Choose the database options to use. The options is 'yml' or 'mysql'_  

>## flat-file:  
 **auto-save-interval-seconds: 1200** - _Save regions to file every this seconds._  
 **backup: true** - _When save, make backup?_  

>## mysql:  
  **db-name: redprotect**  
  **user-name: root**  
  **user-pass: redprotect**  
  **host: localhost**  
  **region-cache-minutes: 2** - _When a player enter in a region, this regions is loaded to cache to improve read time and lower the connections with Mysql. But is only reference. All modifications into this region is updated on database in real time. This region will be removed from cache on X minutes set in this option._  

###Region Settings 
  >**default-owner: #server#** - _The default name for server regions (Using /rp define)._  

  >**world-colors:** - _Define the color of worlds names on your server._  

  >**border:** - _Options for border command._  
  - material: GLOWSTONE - _Material to use as border._  
  - time-showing: 5 - _Time to show the border blocks._  

  >**region-list:** - _Options to list regions with command /rp list._  
  - simple-listing: true- _True to list only name of regions, false to show all info of regions._  
  - hover-and-click-teleport: true - _Enable hover and teleport click under name of regions?_  

  >**autoexpandvert-ondefine: true** - _Auto expand the vertical size of region to min 0 and max to max allowed for that world on use define/redefine commands with wand tool._  

  >**anti-hopper: true** - _Deny player to place hoppers and rails under protected chests._  

  >**drop-type: keep** - _The way that the blocks drop upon region creation. 'drop' drops items, 'remove' removes the blocks without dropping items, and 'keep' doesn't do anything._    

  >**limit-amount: 8000** - _Default limit amount of max blocks a player can protect without "redprotect.limit.blocks.unlimited" or "redprotect.limit.blocks.[amount]" whrere you change [amount] by a number. Use -1 for unlimited._  

  >**claim-amount-per-world: -1** - _The amount of RPs a player can claim in a world. Use -1 to unlimited._  

  >**height-start: 0** - _Height the region starts at, it goes from sky to this value, so 0 would be full sky to bedrock, and 40 would be sky to half way through terrain._  

  >**block-id: FENCE** - _The NAME of the block that you construct regions out of.: 'REDSTONE' or 'FENCE'._  

  >**max-scan: 600** - _The maximum amount of 'block-id' blocks the loop will scan for create a region when claim. [Don't make this -1, it's to stop infinite loops.]_  

  >**date-format: dd/MM/yyyy** - _Date format for register date of created regions. Choose the order of date using this 2 models: 'dd/MM/yyyy' or 'MM/dd/yyyy'_  

  >**claim-amount-per-world: -1** - _This is the limit of claims a player can have by worlds. Use -1 to infinite claims or the permissions "redprotect.claim.limit.<numberLimit>" or  "redprotect.claimunlimited" to specify by group/player._  

  >**record-player-visit-method: ON-LOGIN** - _The method to save player visit. You can choose if update the date for all regions at once on player login using "ON-LOGIN" or update the date by region on each player visit using "ON-REGION-ENTER"._  

  >**portal-across-regions: true** - _Choose if players can across portals if the other side is in other player region._  

  >**allow-sign-interact-tags:** - _A list of allowed sign TAGs to player to player interact in any region, like ChestShops. Can be user the placeholders **{membername}** to check if the tag has the name of a region member, or **{playername}** to check if the tag has the player name._ 

###Worlds allowed to claim regions.
>**allowed-claim-worlds:**
- example_world
- example_world_nether
- example_world_the_end

###Wands:
  >**adminWandID: 374** - _The ID of the selector wand._  
  **infoWandID: 339** - _The ID of the information wand._  

###Private:
  >**use: true** - _Use built-in chest and container protection [private]?._  
  **allow-outside: false** - _Allow chest and all containers protection outside RP regions?._  

###Blocks allowed to protect with [private] signs.
  >**allowed-blocks-use-ids: false** - _Use block IDs instead BlockNames?_  
  **allowed-blocks:**
  - DISPENSER
  - NOTE_BLOCK
  - BED_BLOCK
  - CHEST
  - WORKBENCH
  - FURNACE
  - JUKEBOX
  - ENCHANTMENT_TABLE
  - BREWING_STAND
  - CAULDRON
  - ENDER_CHEST
  - BEACON
  - TRAPPED_CHEST
  - HOPPER
  - DROPPER

###Notify
  >**region-enter: true** - _Use enter notifications for regions?_  
  **region-enter-mode: BOSSBAR** _- If true for enter regions notifications, use chat or bossbar to show notifications? Options: 'BOSSBAR' or 'CHAT'. (Need BossbarAPI, or will be show on chat). If using BossbarAPI, there's a limitation of 64 characters, then if a region have too many players as owner, can show only a part os players._  
  **welcome-mode: BOSSBAR** - _If true for enter regions notifications, use chat, bossbar or title to show welcome messages? Options: 'TITLE', 'BOSSBAR' or 'CHAT'. (Need BossbarAPI, or will be show on chat)_  

###Nether Protection
  >**maxYsize: 128** - _Protect nether roof against players walk or build. If you want to disable, set "maxYsize" value to > 256._  
  **execute-cmd: spawn {player}** - _Command to execute if players get in the roof of nether._  

###Server Protection  
General server protection. Use "[]" to allow all in lists.  
>**deny-potions:** - _Deny potion types. All PotionTypes is here: [PotionTypes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)_
  - INVISIBILITY  

>**deny-playerdeath-by:** - _Deny player get damage by this causes. The list o DamageCauses is here: [DamageCause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)_
  - SUFFOCATION  

>**deny-commands-on-worlds:** - _Deny command on specific worlds._  
    world:  
    - command  

>**nickname-cap-filter:** - _Deny players with same name but diferent capitalization to login on server. This will allow only one instance of player to play on server denning steal or authme bugs with logged players with nickname like "FabioZumbi12" and "fabiozumbi12" to login at same time. **Only for cracked servers running with Essentials Plugin.**_  

>**sign-spy:** - _Will show all text lines of all signs placed by players. Good to see if player are puting server ips or ads._  
     enabled: false  
     only-console: true - _If false, will show for all online players with permission **redprotect.signspy**._  

###Flags  
This is the flag defaults configuration, feel free to edit it.  
The flag can have either true or false default value. Users with required permission can manually toggle these in their own regions.  
>
  **pvp: false**  
  **chest: false**  
  **lever: false**  
  **button: false**  
  **door: false**  
  **allow-potions: true**  
  **smart-door: true**  
  **spawn-monsters: true**  
  **spawn-animals: true**  
  **passives: false**  
  **flow: true**  
  **fire: false**  
  **minecart: false**  
  **allow-home: false**  
  **allow-magiccarpet: true**  
  **mob-loot: false**  


###Flags Configuration
This option defines important options about flags.  
  effects-duration: 5 - _Duration of effects using flag EFFECTS._  
>##enabled-flags:
_Remove the flags from here if you want to disable from /rp flag and deny change the flags state too._  
  - pvp
  - chest
  - lever
  - button
  - door
  - smart-door
  - spawn-monsters
  - spawn-animals
  - passives
  - flow
  - fire
  - minecart
  - allow-potions
  - allow-home
  - allow-magiccarpet
  - mob-loot
>## pvparena-nopvp-kick-cmd: spawn {player} - _Command to execute if the region is arenapvp and not allow players with pvp off._  
>## change-flag-delay:  
  **enable: true** - _Enable countdown to force players wait before change the flag state?_  
  **seconds: 10** - _Time to wait to change the flag value._  
  **flags:** - _Flags to take the delay._  
  - pvp


###Purge
This system wil delete any region with date > "remove-oldest" in days option and will ignore regions for listed players on option "ignore-regions-from-players". This action has no undo, then make shure you put the correct days in this option to avoid premature deletion of regions.
  >**enabled: false**  
  **remove-oldest: 90**  
  **ignore-regions-from-players:**  

###Sell
Like as purge, instead to delete, the system will put to sell all regions with date > "sell-oldest" in days and will ignore regions from players on option "ignore-regions-from-players". (beta)
  >**enabled: true**  
  **sell-oldest: 90**  
  **ignore-regions-from-players:**  

###Update Check:
Check for updates and auto-update?
  >**enable: true**  
  **auto-update: false**  

###Performance
This options can help BIG servers(more than 200 players) to save CPU usage disabling some players and piston events, but be carefull, disabling this events can cause the admin flags "enter", "execute-comand", and messages on enter/exit messages disable. Piston event can allow players without permission to push/get block inside RPs.
  >**disable-onPlayerMoveEvent-handler: false**  
  **disable-PistonEvent-handler: false**  

###Hooks:
Hook with other plugins.
  >**essentials:** - _Hook with essentials to import players last visits to regions where this player is member/owner. Enable this feature, reload the plugin, and set to false again._  
  - import-lastvisits: false  

  >**furniturelib:** - _Hook with furniture lib to remove oldest funitures inside regions of away players._  
  - purge: 
    - ignore-regions-from-players: