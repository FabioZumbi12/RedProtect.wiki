# Tips & Best Practices

Helpful hints and operational advice to ensure smooth management and optimal security on your RedProtect server.

---

## Region Management & Hierarchy

* **Child Region Priorities**: When creating nested sub-regions inside an existing claim, RedProtect automatically increments priority (e.g. priority 0 becomes 1; priority 30 becomes 31). This ensures child claims take precedence over the parent.
* **Plot Security for Mayors**: When delegating plot management to residents using `/rp addadmin`, admins cannot remove the parent town leader or delete the plot without leader authorization.
* **Owner-Exclusive Permissions**: Crucial destructive actions—such as animal breeding, region renaming, and plot deletion—are strictly reserved for region leaders.

---

## Containers & Inventory Security

* **Anti-Hopper Protection**: Enabling anti-hopper protection prevents unauthorized players from breaking blocks directly below locked chests, stopping hopper siphon theft and minecart exploits.
* **Private Signs Outside Regions**: Private chest signs (`[private]`) can protect containers located in the wilderness or inside claims, ensuring personalized security anywhere.
* **Breaking Private Signs**: Only the owner whose username is inscribed on the sign can break or dismantle a private chest lock.
* **Armor Stands & Item Frames**: Modifying or removing items from armor stands and item frames requires region membership or ownership.

---

## Flags & Combat Mechanics

* **PvP and Projectiles**: Setting the `pvp` flag to `false` disables direct melee attacks, arrow strikes, potion splash damage, and fishing hook pulls between players.
* **Knockback Protection**: Use the `push-and-pull` flag to toggle entity attacks and fishing rod knockback separately from standard damage.
* **Mob Spawners**: Turning the `spawn-monsters` flag to `false` disables both natural mob spawning and block monster spawners within the claim boundaries.
* **Interactive Entities**: Setting `passives` to `false` protects livestock and pets from being killed, sheared, leashed, or mounted by non-members.

---

## Administration & Mod Compatibility

* **Modded Machines & Forge Blocks**: On modded servers, enable the `allow-mod` flag on public facilities, spawn hubs, and machine rooms to permit non-members to interact with custom machines and NPCs.
* **Custom Containers**: When running mods like IronChests or SophisticatedBackpacks, list the modded container material names under `flags-configuration.custom-containers` in `config.conf` so they appear inside the `/rp flag chest` management GUI.