# Region Flags

## Contents
* [Overview & Flag GUI](#overview--flag-gui)
* [Normal Player Flags](#normal-player-flags)
* [Admin Flags](#admin-flags)
* [Global World Flags](#global-world-flags)
* [Sign Flags](#sign-flags)
* [Default Flag Values](#default-flag-values)
* [Allowing MOD Entities in Spawn Flags](#allowing-mod-entities-in-spawn-flags)
* [Allowing Custom and MOD Containers in Chest Flag](#allowing-custom-and-mod-containers-in-chest-flag)

---

## Overview & Flag GUI

RedProtect features three flag scopes:
1. **Normal (Player Flags)**: Basic region protection toggles. Region leaders and admins can change these inside their own claims.
2. **Admin Flags**: Advanced flags intended for server administration, minigames, and public facilities.
3. **Global Flags**: World-wide rules that apply only to the wilderness (areas outside any claimed region).

### Using the Flag GUI
Players can manage region flags through an interactive menu by running:
```
/rp flag
```
*(This command must be executed while standing inside the region).*

By default, players have access to this GUI. To revoke access, remove the permission `redprotect.own.panel`.

Admins with the permission `redprotect.command.gui.edit` can customize the arrangement of flag items and separators directly using:
```
/rp flag gui-edit [lines-to-add]
```

---

## Normal Player Flags

* **Permission to set**: `redprotect.flag.<flagname>`
* **Permission to bypass**: `redprotect.flag.bypass.<flagname>`
* **Default values**: Configured under `flags` in `config.conf`.

| Flag | Description |
|---|---|
| **build** | Allow non-members to place and break blocks. Does not override specific restrictions. |
| **pvp** | Allow or deny PvP damage between players inside the region (including bow and fishing rod attacks). |
| **chest** | Protect chests and containers from non-members. Accepts boolean (`true`/`false`), player names, or specific container types (e.g. `CHEST`, `BARREL`, `HOPPER`, `SHULKER_BOX`, `FURNACE`, `ANVIL`, `CAMPFIRE`, `CAULDRON`). Has a dedicated GUI (`/rp flag chest`). |
| **ender-chest** | Control non-member access to ender chests inside the region. |
| **lever** | Allow or deny non-members from using levers and general redstone switches. |
| **button** | Allow or deny non-members from using wooden and stone buttons. |
| **door** | Control access to all wooden/iron doors, trapdoors, and fence gates for non-members. |
| **spawn-monsters** | Allow or deny monster spawning inside the region (including spawners). |
| **spawn-animals** | Allow or deny animal spawning inside the region (including spawners). |
| **passives** | Protect passive mobs from being attacked, interacted with, leashed, or mounted by non-members. |
| **flow** | Allow or deny water and lava flow inside the region. |
| **fire** | Protect against fire spread, fire damage, and explosions on region blocks. |
| **minecart** | Allow or deny non-members from placing and breaking minecarts and boats. |
| **allow-home** | Allow non-members to set homes (`/sethome`) and teleport back (`/home`) inside the region. |
| **allow-magiccarpet** | Allow non-members to fly using MagicCarpet inside the region. |
| **smart-door** | Allow players with door/build permissions to open iron doors/trapdoors with a click, and open double doors simultaneously. |
| **use-potions** | Allow or deny drinking or splashing potions inside the region. |
| **mob-loot** | Allow or deny mobs from picking up or altering blocks inside the region. |
| **flow-damage** | Allow or deny flowing liquids from breaking blocks. |
| **iceform-player** | Allow or deny ice formation caused by players wearing Frost Walker boots. |
| **iceform-world** | Allow or deny ice and snow formation caused by entities (e.g. Snow Golems). |
| **allow-fly** | When set to `false`, disables player flight while inside the region, restoring it upon exit. |
| **teleport** | Allow or deny using ender pearls and chorus fruit inside the region. |
| **clan** | Automatically add or remove clan members to the region. Only the clan leader can view and use this flag. Requires SimpleClans. |
| **can-grow** | Allow or deny crop and farm plant growth inside the region. |
| **allow-spawners** | Allow non-members to place or remove monster spawners (if allowed by spawner plugins). |
| **leaves-decay** | Allow or deny natural leaf decay inside the region. |
| **allow-effects** | Allow or deny status effects (potions/beacons) inside the region. Effects are cleared if set to `false`. |
| **redstone** | Allow non-members to interact with redstone components (levers and buttons have their own flags). |
| **block-transform** | Allow or deny block transformations such as concrete solidification, ice melting, coral fading, and farmland hydration/trampling. |
| **push-and-pull** | Allow or deny knockback attacks and fishing hook pulls against players and living entities. Supports boolean values or player exceptions (`/rp flag push-and-pull <true/false/player>`). |
| **can-back** | Allow or deny players using `/back` to return to this region after death or teleportation. |
| **can-pet** | Allow or deny pets (such as MyPet) inside the region. |
| **can-collide** | Enable or disable player collisions inside the region. |
| **can-hunger** | Enable or disable player hunger depletion inside the region. |

---

## Admin Flags

* **Permission to set**: `redprotect.flag.admin.<flagname>`
* **Permission to bypass**: `redprotect.flag.admin.<flagname>.bypass`
* **Permission for normal players to use**: `redprotect.flag.<flagname>`
* **To remove an admin flag**: `/rp flag <flagname> remove`
* Commands triggered upon entry or exit support the placeholder `{player}`.

| Flag | Description | Usage / Syntax |
|---|---|---|
| **player-enter-command** | Execute commands as the player when entering the region. | `/rp flag player-enter-command [cmd1], [cmd2], ...` |
| **player-exit-command** | Execute commands as the player when exiting the region. | `/rp flag player-exit-command [cmd1], [cmd2], ...` |
| **server-enter-command** | Execute console commands when a player enters the region. | `/rp flag server-enter-command [cmd1], [cmd2], ...` |
| **server-exit-command** | Execute console commands when a player exits the region. | `/rp flag server-exit-command [cmd1], [cmd2], ...` |
| **invincible** | Make players, mobs, and villagers invincible inside the region. | `/rp flag invincible [true/false]` |
| **minefarm** | Allow players to mine only ore blocks inside the region. | `/rp flag minefarm [true/false]` |
| **treefarm** | Allow players to cut only tree/log blocks inside the region. | `/rp flag treefarm [true/false]` |
| **effects** | Grant specific potion effects to players while inside the region; cleared upon exit. | `/rp flag effects [EFFECT1] [AMPLIFIER], [EFFECT2] [AMPLIFIER], ...` |
| **sign** | Enable compatibility with sign shops (such as ChestShop) and prevent sign exploits. | `/rp flag sign [true/false]` |
| **enter** | Allow or deny non-members from entering the region. Bypass permission: `redprotect.region-enter.<regionName>`. | `/rp flag enter [true/false]` |
| **exit** | Allow or deny non-members from leaving the region. Bypass permission: `redprotect.region-exit.<regionName>`. | `/rp flag exit [true/false]` |
| **up-skills** | Allow or deny skill leveling and abilities inside the region (e.g. McMMO). | `/rp flag up-skills [true/false]` |
| **can-back** | Prevent players from using `/back` to return to this region after death or teleport. | `/rp flag can-back [true/false]` |
| **pvparena** | Designate region as a PvP Arena, preventing players with `/pvp off` from entering. Requires PvPManager. | `/rp flag pvparena [true/false]` |
| **allow-mod** | Allow interaction with mod machines/blocks on modded servers (e.g. Forge/Cauldron). | `/rp flag allow-mod [true/false]` |
| **deny-enter-items** | Prevent players carrying specified items from entering the region. | `/rp flag deny-enter-items` *(opens item GUI)* |
| **allow-enter-items** | Allow only players carrying specified items to enter the region. | `/rp flag allow-enter-items` *(opens item GUI)* |
| **allow-place** | Allow non-members to place only specified blocks/items in the region. | `/rp flag allow-place` *(opens item GUI)* |
| **allow-break** | Allow non-members to break only specified blocks/items in the region. | `/rp flag allow-break` *(opens item GUI)* |
| **deny-place** | Prevent placing specified blocks/materials in the region even for members/leaders (unless player has `redprotect.bypass`). Also blocks bucket empties. | `/rp flag deny-place` *(opens item GUI or accepts comma-separated list)* |
| **deny-break** | Prevent breaking specified blocks/materials in the region even for members/leaders (unless player has `redprotect.bypass`). Also blocks bucket fills. | `/rp flag deny-break` *(opens item GUI or accepts comma-separated list)* |
| **respawn-location** | Set a custom respawn location when a player dies inside this region. Accepts `tppoint` or coordinates. | `/rp flag respawn-location <tppoint\|[world x y z [yaw pitch]]>` |
| **allow-create-portal** | Allow or deny portal creation within player regions (including incoming Nether portals). | `/rp flag allow-create-portal [true/false]` |
| **portal-enter** | Allow or deny players entering portals inside this region. | `/rp flag portal-enter [true/false]` |
| **portal-exit** | Allow or deny players arriving through a portal if the destination region has this flag. | `/rp flag portal-exit [true/false]` |
| **allow-cmds** | Whitelist only specified commands (excluding `/rp`) allowed in this region. | `/rp flag allow-cmds cmd:[cmd1] arg:[arg], cmd:[cmd2], ...` |
| **deny-cmds** | Blacklist specific commands blocked in this region. | `/rp flag deny-cmds cmd:[cmd1] arg:[arg], cmd:[cmd2], ...` |
| **can-pet** | Deny and despawn pets inside the region (e.g. MyPet). | `/rp flag can-pet [true/false]` |
| **can-projectiles** | Deny launching any projectiles within the region. | `/rp flag can-projectiles [true/false]` |
| **mob-loot** | Deny mob griefing inside the region (e.g. Endermen picking blocks, Wither damage). | `/rp flag mob-loot [true/false]` |
| **can-hunger** | Set to `false` to prevent players from losing hunger inside the region. | `/rp flag can-hunger [true/false]` |
| **player-damage** | Set to `false` to prevent players from taking any damage inside the region. | `/rp flag player-damage [true/false]` |
| **forcefly** | Force flight mode for all players in any gamemode while inside the region. | `/rp flag forcefly [true/false]` |
| **gamemode** | Set player gamemode on entry and revert to world default upon exit. | `/rp flag gamemode <survival\|creative\|adventure\|spectator>` |
| **forcepvp** | Force PvP state on or off inside the region. Requires PvPManager. | `/rp flag forcepvp [true/false]` |
| **can-pickup** | Allow or deny picking up items inside the region. | `/rp flag can-pickup [true/false]` |
| **can-drop** | Allow or deny dropping items inside the region (includes inventory click/drag drops). | `/rp flag can-drop [true/false]` |
| **keep-inventory** | Keep player inventory upon dying inside the region. | `/rp flag keep-inventory [true/false]` |
| **keep-levels** | Keep player experience levels upon dying inside the region. | `/rp flag keep-levels [true/false]` |
| **cmd-onhealth** | Execute commands when player health drops to or below a specified threshold. | `/rp flag cmd-onhealth health:[1-20] cmd:[cmd1], health:[1-20] cmd:[cmd2]` |
| **can-death** | Prevent player death by capping minimum health at 1 HP. | `/rp flag can-death [true/false]` |
| **max-players** | Cap the maximum concurrent players allowed inside the region. | `/rp flag max-players [number]` |
| **cropsfarm** | Allow harvesting only farming and crop blocks. | `/rp flag cropsfarm [true/false]` |
| **spawn-wither** | Allow or deny players from building and spawning the Wither boss. | `/rp flag spawn-wither [true/false]` |
| **dynmap** | Show or hide the region outline on Dynmap. | `/rp flag dynmap [true/false]` |
| **particles** | Spawn ambient particle effects across the region volume. | `/rp flag particles [type] [amount] [offsetx] [offsety] [offsetz] [velocity]` |
| **can-move** | Freeze player movement inside the region. | `/rp flag can-move [true/false]` |
| **can-collide** | Toggle player collision inside the region. | `/rp flag can-collide [true/false]` |

---

## Global World Flags

Global flags apply to the wilderness of each world (areas outside any claimed region).  
These are configured in `plugins/RedProtect/globalflags.yml`. Changes take effect after running `/rp reload`.

| Global Flag | Description |
|---|---|
| **build** | Allow or deny building in the wilderness of this world. |
| **pvp** | Allow or deny PvP in the wilderness of this world. |
| **entity-block-damage** | Prevent explosive entities (creepers, TNT, fireballs) from damaging blocks in wilderness. |
| **fire-block-damage** | Prevent fire and explosion block destruction in wilderness. |
| **fire-spread** | Prevent fire from spreading in wilderness. |
| **player-hurt-monsters** | Prevent players from damaging monsters in wilderness. |
| **player-hurt-passives** | Prevent players from damaging passive animals in wilderness. |
| **spawn-monsters** | Prevent monsters from spawning naturally in wilderness. |
| **spawn-animals** | Prevent animals from spawning naturally in wilderness. |
| **remove-entities-not-allowed-to-spawn** | Remove disallowed entities on chunk load in wilderness. |
| **deny-item-usage** | Blacklist specific items from being used in wilderness. |
| **allow-elytra** | Allow or deny elytra gliding and configure elytra boost per world. |
| **iceform-by** | Allow or deny ice formation by players or entities in wilderness. |
| **player-velocity** | Set default walk and fly speed multipliers for the world. |
| **if-interact-false** | Whitelist specific blocks/entities players can interact with even when interaction is denied. |
| **on-enter-cmds** | Execute commands when a player enters this world. |
| **on-exit-cmds** | Execute commands when a player leaves this world. |
| **command-ranges** | Restrict specific commands outside defined min-y and max-y height limits. |
| **liquid-flow** | Allow or deny fluid flow (water/lava) in wilderness. |
| **allow-changes-of** | Toggle physics changes for water flow, lava flow, leaf decay, and liquid damage. |
| **invincible** | Make players and passive mobs invincible in wilderness. |
| **player-canpickup** | Allow or deny picking up items in wilderness. |
| **player-candrop** | Allow or deny dropping items in wilderness. |

---

## Sign Flags

Players can toggle region flags using signs inside their claims without opening the GUI or typing full commands.

1. Place a sign inside the claimed region.
2. Write `[flag]` on the first line.
3. Write the **flag name** on the second line.
4. The sign will automatically populate with the current value and allow click interactions to toggle it.

*(If you rename the region, replace the sign to bind it to the new name).*

---

## Default Flag Values

You can customize the default values assigned to newly created player regions in `config.conf` under the `flags` section:

```hocon
flags {
    build=false
    chest=false
    door=false
    fire=false
    flow=false
    lever=false
    button=false
    pvp=false
    spawn-monsters=true
    spawn-animals=true
    passives=false
}
```

---

## Allowing MOD Entities in Spawn Flags

To allow or block modded entities in the `spawn-monsters` and `spawn-animals` flag GUI, register their entity type names in `config.conf` under `flags-configuration`:

```hocon
flags-configuration {
    mod-entities {
        animals=[
            "EXAMPLE_MOD_ANIMAL"
        ]
        monsters=[
            "VAMPIRISM_ADVANCED_HUNTER",
            "VAMPIRISM_ADVANCED_VAMPIRE"
        ]
    }
}
```
Custom mob textures and GUI head skins can be configured in `textures.conf`.

---

## Allowing Custom and MOD Containers in Chest Flag

The `chest` flag supports granular container control, allowing region owners to choose exactly which types of containers non-members can access. Custom block materials and modded containers can be added to the management GUI.

Register block names in `config.conf` under `flags-configuration`:

```hocon
flags-configuration {
    custom-containers=[
        "IRONCHEST_IRON_CHEST",
        "CUSTOM_CONTAINER"
    ]
}
```

### Chest Flag GUI
When a player executes `/rp flag chest` or clicks the chest icon in the flag panel (requires `redprotect.flag.chest-gui` permission):
* An interactive, paginated menu opens listing all supported vanilla containers (chests, barrels, hoppers, shulker boxes, furnaces, blast furnaces, smokers, brewing stands, anvils, campfires, cauldrons, dispensers, droppers) along with custom containers configured above.
* Players can toggle access per container type or use **Allow All** / **Allow None** buttons.