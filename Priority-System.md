# Priority System

The RedProtect priority system allows overlapping and nested regions to coexist peacefully. By defining priority values, server administrators and players can create towns, plots, minigames, and special sub-zones (such as shops, arenas, or safehouses) with distinct flags and rules.

---

## Contents
* [How Priority Works](#how-priority-works)
* [Automatic Priority Assignment](#automatic-priority-assignment)
* [Flag Inheritance & Overriding](#flag-inheritance--overriding)
* [Block Limit Accounting](#block-limit-accounting)
* [Commands](#commands)

---

## How Priority Works

When two or more regions overlap at a player's coordinates, RedProtect queries the region with the **highest numerical priority**:

* **Higher Priority (e.g. 10)**: Takes precedence. Its flags, permissions, and settings override any underlying parent claims.
* **Lower Priority (e.g. 0)**: Acts as the base environment. Its rules apply anywhere inside the perimeter that is not overridden by a child plot.

---

## Automatic Priority Assignment

RedProtect automatically manages priority levels based on region hierarchy:

1. **Standalone Regions**: Assigned a default priority of `0`.
2. **Nested Child Regions**: When a smaller claim is created completely inside an existing region owned by the same leader, RedProtect assigns a higher positive priority (e.g. `1` or higher).
3. **Parent Enclosures**: When a larger region is claimed around an existing smaller claim, the surrounding region receives a lower base priority.

---

## Flag Inheritance & Overriding

Child regions allow specific exceptions to general rules:

* **Example Scenario**:
  * **Town Region** (Priority 0): `pvp=false`, `chest=false`, `build=false`.
  * **PvP Arena Plot** (Priority 5): `pvp=true`, `can-drop=false`.
  * **Public Storage Plot** (Priority 5): `chest=true`.

A player entering the PvP Arena within the town can engage in combat because Priority 5 overrides the Town's Priority 0. When leaving the arena back into the town streets, PvP is immediately protected again.

---

## Block Limit Accounting

RedProtect handles claim block consumption intelligently for nested plots:

1. **Completely Enclosed Child Regions**: If a leader claims a child plot entirely within their own existing parent region, the child region **does not consume additional claim blocks** from the leader's limit.
2. **Different Owners**: If a resident creates a claim inside a town owned by another player (e.g. via permission), the plot draws from the resident's individual block quota.
3. **Partially Overlapping Claims**: If a region only partially intersects another claim, the entire area of the new region is deducted from the player's block pool.

---

## Commands

Leaders and administrators can view and manually adjust region priority:

* **Set Region Priority**:
  ```
  /rp priority <value> [regionName]
  ```
* **View Current Priority**:
  ```
  /rp info [regionName]
  ```