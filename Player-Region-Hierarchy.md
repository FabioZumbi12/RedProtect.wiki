# Player Region Hierarchy

RedProtect implements a 3-tier rank hierarchy within every claimed region: **Member**, **Admin**, and **Leader**.

This structure allows region owners to safely delegate building rights and plot administration to friends or residents without risking region deletion, unwanted flag changes, or ownership loss.

---

## Rank Roles & Permissions

| Capability | Member | Admin | Leader |
|---|:---:|:---:|:---:|
| Build, break, and interact with blocks | Yes | Yes | Yes |
| Open regional containers and chests | Yes | Yes | Yes |
| Interact with redstone and doors | Yes | Yes | Yes |
| Add or remove members (`/rp am`, `/rp rm`) | No | Yes | Yes |
| Promote or demote admins (`/rp aa`, `/rp ra`) | No | Yes | Yes |
| Configure region flags (`/rp flag`) | No | Yes | Yes |
| Change welcome messages (`/rp welcome`) | No | Yes | Yes |
| Add new leaders (`/rp al`) | No | No | Yes |
| Demote leaders (`/rp rl`) | No | No | Yes |
| Create nested child regions inside this claim | No | No | Yes |
| Adjust region priority (`/rp priority`) | No | No | Yes |
| Rename the region (`/rp rename`) | No | No | Yes |
| Delete the region (`/rp delete`) | No | No | Yes |
| View region in personal list (`/rp list`) | No | No | Yes |

---

## Rank Definitions

### Member
Members are trusted builders. They can freely build, mine, and interact within the claim according to active flags, but cannot alter region settings, manage members, or delete the land.

### Admin
Admins act as region managers. They can invite new members, remove members, and adjust region flags. In nested town setups, admins can manage their allocated plot without affecting other areas of the town. They cannot delete the region or remove the region leader.

### Leader
The creator of a claim is automatically its initial Leader. Leaders have complete authority over the claim: they can add co-leaders, sub-divide the area into child regions, adjust region priorities, transfer ownership, and delete the claim.

---

## Managing Roles

Region leaders and admins can adjust player ranks using the following commands:

* **Promote to Member**:
  ```
  /rp addmember <player> [regionName] [world]
  ```
* **Remove Member**:
  ```
  /rp removemember <player> [regionName] [world]
  ```
* **Promote to Admin**:
  ```
  /rp addadmin <player> [regionName] [world]
  ```
* **Demote Admin**:
  ```
  /rp removeadmin <player> [regionName] [world]
  ```
* **Add Co-Leader**:
  ```
  /rp addleader <player> [regionName] [world]
  ```
  *(Requires confirmation by the target player via `/rp lyes` or `/rp lno`, unless the sender holds the permission `redprotect.command.addleader.bypass`).*
* **Demote Leader**:
  ```
  /rp removeleader <player> [regionName] [world]
  ```

---

## Child Region Protection
When an admin is appointed over a child plot inside a larger parent town, they are strictly prevented from demoting or removing the parent town leader. The town mayor maintains ultimate jurisdiction over all plots within their city.