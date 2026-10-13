# Getting Started with RedProtect

This guide covers everything required to install RedProtect, configure your preferred claiming mode, and protect your first piece of land.

---

## Contents
* [Installation](#installation)
* [Claiming Modes](#claiming-modes)
* [Claiming with Protection Blocks](#claiming-with-protection-blocks)
* [Claiming with the Wand Tool](#claiming-with-the-wand-tool)
* [Expanding a Region](#expanding-a-region)
* [Starter Homes](#starter-homes)
* [Creating Towns and Plots](#creating-towns-and-plots)
* [Private Chest Signs](#private-chest-signs)
* [Video Tutorials](#video-tutorials)

---

## Installation

1. Download the latest `RedProtect-Spigot.jar` from [SpigotMC](https://www.spigotmc.org/resources/redprotect.15841/) or GitHub Releases.
2. Place the jar file inside your server's `plugins/` directory.
3. Start or restart the server to generate default configurations, databases, and localization files.
4. Customize `config.conf` to match your server preferences and choose your language file.
5. Apply changes at any time by running `/rp reload`.

---

## Claiming Modes

RedProtect supports three claiming modes, configured per-world in `config.conf` under `region-settings > claim > world-types`:

* **BLOCK**: Players enclose areas using fences or redstone wire, then place a `[rp]` sign.
* **WAND**: Players select corners using a designated tool (default: glass bottle) and run `/rp claim`.
* **BOTH**: Allows players to use either method in the world.

---

## Claiming with Protection Blocks

Protection by blocks is enabled by default and requires no special tools:

1. Enclose your build with a continuous rectangular or square boundary made of fence posts or redstone dust on the ground.
2. Place a sign attached to or directly next to the perimeter fence.
3. Write `[rp]` on the **first line**.
4. *(Optional)* Write a name for your region on the **second line**. Leaving it blank assigns an automatic name.
5. *(Optional)* Add trusted players as initial leaders by placing their names on the **third** and **fourth** lines.
6. Once placed, RedProtect verifies the perimeter. If valid, the sign updates and the claim is secured.

---

## Claiming with the Wand Tool

Wand claiming allows quick two-point cuboid selections similar to WorldEdit:

1. Obtain the selection wand by running `/rp wand` (or assign it through server starter kits).
2. Right-click the first corner block of the desired area.
3. Left-click the diagonally opposite corner block.
4. Preview the selection boundary with `/rp border`.
5. Claim the land by running:
   ```
   /rp claim [regionName] [additionalLeader]
   ```
   *(Both arguments are optional; leaving them blank generates an automatic region name).*
6. Server administrators can create unowned server regions using:
   ```
   /rp define <regionName>
   ```

---

## Expanding a Region

Players with the permission `redprotect.command.redefine` can expand or shrink an existing claim:

1. Stand inside or near the existing region.
2. Use the wand tool to select two new opposite corners enclosing the desired new perimeter.
3. Execute the command:
   ```
   /rp redefine [regionName]
   ```
   *(If standing inside the region, the region name argument is optional).*
4. If the player possesses sufficient claim blocks, the boundary updates immediately.

---

## Starter Homes

RedProtect allows new players to paste a pre-made, fully protected starter house:

1. Grant the player rank the permission `redprotect.command.start`.
2. Players with zero existing claims can execute:
   ```
   /rp start
   ```
3. A confirmation prompt displays instructions. Confirming with `/rp start ok` pastes the starter schematic on flat solid ground and claims the area automatically.
4. Server owners can customize the schematic file and pasting method (built-in or WorldEdit) in `config.conf`.

---

## Creating Towns and Plots

RedProtect enables leaders to sub-divide large properties into child claims for shops, apartments, and town plots:

1. **Create the Town**: An administrator or town mayor defines a large parent region covering the entire town perimeter.
2. **Create Child Plots**: The mayor or an admin selects individual plots inside the town boundary and claims them with `/rp claim` or `/rp define`.
3. **Assign Plot Admins**: Promote resident players within their specific plot:
   ```
   /rp addadmin <player> <plotRegionName>
   ```
4. **Safety & Hierarchy**:
   * Residents managing child plots cannot delete the parent town region.
   * Residents cannot remove the town mayor from child plots.
   * Streets and public facilities inside the town remain fully protected by the parent region.

---

## Private Chest Signs

In addition to region-wide container flags, players can lock individual chests, barrels, and inventory blocks using signs:

1. Place a sign directly against or on top of the container.
2. Write `[private]` on the **first line**.
3. Leave the **second line** blank (your username is automatically assigned).
4. *(Optional)* List up to two additional usernames on the **third** and **fourth** lines to allow shared access.

Only the owner whose name appears on the sign can remove or break the lock.

---

## Video Tutorials

* **Fence Protection Guide**: [Watch on YouTube](https://www.youtube.com/watch?v=qKIB8UeYiJ4)
* **Wand Claiming Guide**: [Watch on YouTube](https://www.youtube.com/watch?v=4sOey5vcarw)
* **Comprehensive Portuguese Walkthrough**: [Watch on YouTube](https://youtu.be/ov3iNz_qKwY?t=16)