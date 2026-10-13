# Portal Creation

RedProtect allows server owners and builders to turn any region into an instant teleportation gateway that transports players directly into another destination region or world.

---

## Contents
* [Overview](#overview)
* [Step-by-Step Instructions](#step-by-step-instructions)
* [Configuring Portal Flags](#configuring-portal-flags)
* [Removing a Portal](#removing-a-portal)

---

## Overview

A RedProtect portal consists of two linked regions:
1. **Source Region (Entrance)**: The physical frame or area that detects when a player steps inside.
2. **Destination Region (Exit)**: The target region where the player appears, teleporting to its configured `/rp settp` point.

The destination region can reside in the same world or across another dimension (e.g. Nether, End, or custom worlds).

---

## Step-by-Step Instructions

1. **Set Destination Teleport Point**:
   * Teleport to your desired destination region.
   * Stand at the exact arrival spot and run:
     ```
     /rp settp
     ```
   *(If the destination region does not exist yet, you can create it later, but the link will only activate once both regions are present).*

2. **Select the Portal Entrance**:
   * Hold the wand tool (`/rp wand`).
   * Right-click the first corner and left-click the opposite corner of your portal frame (can be horizontal or vertical).

3. **Create the Linked Portal Region**:
   * Execute the portal command:
     ```
     /rp createportal <newPortalRegionName> <destinationRegionName> [destinationWorld]
     ```
   *(This command creates the new region and automatically assigns the internal `set-portal` flag).*

---

## Configuring Portal Flags

Portals function as standard regions and can be configured with all RedProtect flags:

* **Entry/Exit Control**: Use flags `portal-enter` and `portal-exit` to restrict transit.
* **Particle Effects**: Add atmospheric visual effects inside the portal volume:
  ```
  /rp flag <portalRegionName> particles PORTAL 10 0.5 0.5 0.5 0.1
  ```
* **Sound Effects & Commands**: Trigger player entry commands or potion effects upon passage.

---

## Removing a Portal

To dismantle a portal, choose one of two methods:

* **Delete the Region**:
  ```
  /rp delete <portalRegionName> [world]
  ```
* **Disable Portal Functionality Only** (retains plot protection):
  ```
  /rp flag <portalRegionName> set-portal remove
  ```