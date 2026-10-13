# Permissions

## Contents
* [Overview](#overview)
* [Default Permission Groups](#default-permission-groups)
* [Command Permissions](#command-permissions)
* [Claim and Block Limits](#claim-and-block-limits)
* [Flag Management & GUI Permissions](#flag-management--gui-permissions)
* [Bypass Permissions](#bypass-permissions)

---

## Overview
RedProtect follows a consistent permission naming convention. Every player command has a direct permission node, and administrative variants use the `redprotect.command.admin.*` namespace.

---

## Default Permission Groups
RedProtect pre-defines convenient parent permission nodes in `plugin.yml`:

| Group Permission | Recommended Target | Description |
|---|---|---|
| `redprotect.command.user` | Default players | Grants all standard player commands (claim, redefine, flags GUI, member management, info, list, teleport to own claims, etc.). |
| `redprotect.command.admin` | Staff & Administrators | Grants all standard administrative commands (define, redefine other claims, admin flags, regen, teleport, limits management). |

---

## Command Permissions

Commands are assigned dedicated permission nodes for regular players and staff:

| Command | Player Permission | Admin Permission |
|---|---|---|
| `/rp claim` | `redprotect.command.claim` | `redprotect.command.admin.claim` |
| `/rp define` | — | `redprotect.command.define` |
| `/rp redefine` | `redprotect.command.redefine` | `redprotect.command.admin.redefine` |
| `/rp delete` | `redprotect.command.delete` | `redprotect.command.admin.delete` |
| `/rp rename` | `redprotect.command.rename` | `redprotect.command.admin.rename` |
| `/rp flag` | `redprotect.command.flag` | `redprotect.command.admin.flag` |
| `/rp info` | `redprotect.command.info` | `redprotect.command.admin.info` |
| `/rp list` | `redprotect.command.list` | `redprotect.command.admin.list` |
| `/rp near` | `redprotect.command.near` | `redprotect.command.admin.near` |
| `/rp teleport` | `redprotect.command.teleport` | `redprotect.command.admin.teleport` |
| `/rp settp` / `/rp deltp` | `redprotect.command.settp` | `redprotect.command.admin.settp` |
| `/rp border` | `redprotect.command.border` | `redprotect.command.admin.border` |
| `/rp welcome` | `redprotect.command.welcome` | `redprotect.command.admin.welcome` |
| `/rp priority` | `redprotect.command.priority` | `redprotect.command.admin.priority` |
| `/rp kick` | `redprotect.command.kick` | `redprotect.command.admin.kick` |
| `/rp regen` / `/rp undo` | — | `redprotect.command.regen` |

---

## Claim and Block Limits

Limits can be assigned to player ranks using permissions:

| Permission Node | Description | Example |
|---|---|---|
| `redprotect.limits.claim.<amount>` | Maximum number of regions a player can claim | `redprotect.limits.claim.10` |
| `redprotect.limits.blocks.<amount>` | Maximum number of total claim blocks a player can own | `redprotect.limits.blocks.25000` |
| `redprotect.limits.claim.unlimited` | Removes the claim limit | `redprotect.limits.claim.unlimited` |
| `redprotect.limits.blocks.unlimited` | Removes the block limit | `redprotect.limits.blocks.unlimited` |

---

## Flag Management & GUI Permissions

| Permission | Description |
|---|---|
| `redprotect.own.panel` | Allows opening the interactive Flags GUI (`/rp flag`). Granted by default. |
| `redprotect.command.gui.edit` | Allows administrators to edit the GUI item layout via `/rp flag gui-edit`. |
| `redprotect.flag.<flagname>` | Allows setting a specific normal player flag. |
| `redprotect.flag.admin.<flagname>` | Allows setting an admin flag. |
| `redprotect.flag.chest-gui` | Allows opening and configuring the container selection GUI for the `chest` flag (`/rp flag chest`). Included in `redprotect.command.user`. |
| `redprotect.flag.item-gui` | Allows using the item inventory GUI for item-based flags (`allow-place`, `allow-break`, `deny-place`, `deny-break`, `allow-enter-items`, `deny-enter-items`). |
| `redprotect.flag.spawn-mob-gui` | Allows opening the entity selector GUI for `spawn-animals` and `spawn-monsters` flags. |

---

## Bypass Permissions

| Permission | Description |
|---|---|
| `redprotect.bypass` | Complete bypass of all protection rules (building, breaking, opening containers, bypassing deny-place/break, enter restrictions). |
| `redprotect.bypass.define-max-distance` | Allows bypassing the `max_scan` selection area limit when defining regions with `/rp pos1` and `/rp pos2`. |
| `redprotect.flag.bypass.<flagname>` | Bypass a specific normal flag inside regions. |
| `redprotect.flag.admin.<flagname>.bypass` | Bypass a specific admin flag inside regions. |
| `redprotect.region-enter.<regionName>` | Allows entering a specific region even if the `enter` flag is set to false. |
| `redprotect.region-exit.<regionName>` | Allows leaving a specific region even if the `exit` flag is set to false. |

---

For a complete list of raw permission definitions, view [plugin.yml](https://github.com/FabioZumbi12/RedProtect/blob/master/RedProtect-Spigot/src/main/resources/plugin.yml) in the source repository.