# Frequently Asked Questions

Answers to the most common configuration, permissions, and gameplay questions regarding RedProtect.

---

## Claiming & Selection

### How do I switch from fence claiming to wand claiming like GriefPrevention?
In `config.conf`, navigate to:
```hocon
region-settings {
    claim {
        world-types {
            "world_name"=WAND
        }
    }
}
```
Set the value to `WAND` (or `BOTH` to support both methods simultaneously), then run `/rp reload`.

### How can players get the wand tool?
Players can obtain the wand by running `/rp wand`. You can also configure server starter kits or reward commands to give the configured wand item (default: Glass Bottle).

### How do I bypass the maximum area limit when creating large server claims?
Server administrators with the permission `redprotect.bypass.define-max-distance` can define arbitrarily large regions with `/rp pos1` and `/rp pos2`, ignoring the `region_settings.max_scan` limit.

---

## Region Administration & Permissions

### How do I protect spawn or server buildings from being purged?
Create server claims using:
```
/rp define <regionName>
```
Claims created with `/rp define` are assigned to `#server#` and are permanently exempt from the auto-purge and auto-sell cleanup engines. For existing player claims, use `/rp can-purge <regionName>` to toggle purge eligibility.

### How do I allow players to manage flags via the visual menu?
The command `/rp flag` opens an interactive GUI when run inside a claim. Regular players have access to this command by default. To restrict it, negate the permission node `redprotect.own.panel`.

### How do I grant additional claim blocks to VIP or donor ranks?
Assign permission nodes specifying limits in your permission manager (e.g. LuckPerms):
* Block limit: `redprotect.limits.blocks.<amount>` (e.g. `redprotect.limits.blocks.25000`)
* Claim count limit: `redprotect.limits.claim.<amount>` (e.g. `redprotect.limits.claim.10`)
* Unlimited: `redprotect.limits.blocks.unlimited` and `redprotect.limits.claim.unlimited`

---

## Flags & Interactions

### How do I allow non-members to open specific containers (e.g., only chests or anvils)?
Run `/rp flag chest` or click the chest icon in `/rp flag` to open the Container Management GUI. You can toggle access for individual container types (chests, barrels, furnaces, anvils, cauldrons, etc.) or click "Allow All" / "Allow None".

### How do I support custom mod containers (e.g., Iron Chests)?
Add the block material names to `flags-configuration.custom-containers` in `config.conf`. These blocks will then appear in the `/rp flag chest` GUI.

### How do I prevent players from losing items or getting knocked around by fishing hooks?
Use the `push-and-pull` flag:
```
/rp flag push-and-pull false
```
This disables knockback from entity attacks and fishing hook pulls.

---

## Maintenance & Troubleshooting

### How do I apply configuration changes without restarting the server?
Run `/rp reload` to refresh configuration files, global flags, and memory caches. To reload configuration without reloading regions from disk, run `/rp reload-config`.

### Why are placeholders not resolving in my scoreboard plugin?
Ensure PlaceholderAPI is installed and up-to-date. RedProtect registers its expansion natively with persistent hooks (`%redprotect_in_region%`, `%redprotect_used_claims%`, etc.). No external cloud downloads are required. Run `/papi reload` after installing RedProtect.