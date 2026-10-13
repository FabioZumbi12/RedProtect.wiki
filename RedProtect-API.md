# RedProtect Developer API

RedProtect provides an extensive Java API allowing third-party plugins to query regions, check player build permissions, read and modify flags, and hook into land management events.

---

## Contents
* [Maven Dependency](#maven-dependency)
* [Checking if RedProtect is Enabled](#checking-if-redprotect-is-enabled)
* [Getting a Region at a Location](#getting-a-region-at-a-location)
* [Checking Build Permissions](#checking-build-permissions)
* [Reading and Modifying Flags](#reading-and-modifying-flags)
* [Retrieving Region Leaders and Members](#retrieving-region-leaders-and-members)

---

## Maven Dependency

Add the RedProtect repository and core dependency to your project's `pom.xml`:

```xml
<repositories>
    <repository>
        <id>redprotect-repo</id>
        <url>https://raw.githubusercontent.com/FabioZumbi12/RedProtect/mvn-repo/</url>
    </repository>
</repositories>

<dependencies>
    <!-- RedProtect Core -->
    <dependency>
        <groupId>br.net.fabiozumbi12.RedProtect</groupId>
        <artifactId>RedProtect-Core</artifactId>
        <version>LATEST</version>
        <scope>provided</scope>
    </dependency>

    <!-- RedProtect Spigot Implementation -->
    <dependency>
        <groupId>br.net.fabiozumbi12.RedProtect</groupId>
        <artifactId>RedProtect-Spigot</artifactId>
        <version>LATEST</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

Also add `RedProtect` to `softdepend` or `depend` in your `plugin.yml`.

---

## Checking if RedProtect is Enabled

Verify that RedProtect is present and ready before interacting with the API:

```java
import br.net.fabiozumbi12.RedProtect.Bukkit.RedProtect;
import org.bukkit.Bukkit;
import org.bukkit.plugin.Plugin;

public class MyPlugin {

    public static boolean isRedProtectAvailable() {
        Plugin plugin = Bukkit.getPluginManager().getPlugin("RedProtect");
        return plugin != null && plugin.isEnabled();
    }
}
```

---

## Getting a Region at a Location

Retrieve the highest-priority region at a player's position:

```java
import br.net.fabiozumbi12.RedProtect.Bukkit.RedProtect;
import br.net.fabiozumbi12.RedProtect.Bukkit.Region;
import org.bukkit.Location;
import org.bukkit.entity.Player;

public class RegionHelper {

    public static Region getRegion(Player player) {
        if (!MyPlugin.isRedProtectAvailable()) {
            return null;
        }
        return RedProtect.get().getAPI().getRegion(player.getLocation());
    }

    public static Region getRegionAt(Location location) {
        if (!MyPlugin.isRedProtectAvailable()) {
            return null;
        }
        return RedProtect.get().getAPI().getRegion(location);
    }
}
```
*(Returns `null` if the location resides in the wilderness).*

---

## Checking Build Permissions

Validate whether a player has permission to build, break, or modify blocks at a given location:

```java
Region region = RegionHelper.getRegion(player);

if (region != null) {
    if (region.canBuild(player)) {
        // Player is a member/admin/leader or bypasses build restrictions
    } else {
        // Player is restricted from building in this region
    }
} else {
    // Wilderness - check global wilderness build rules if applicable
}
```

---

## Reading and Modifying Flags

Query active flag values or alter them programmatically:

```java
Region region = RegionHelper.getRegion(player);

if (region != null) {
    // Check if PvP is allowed
    boolean pvpAllowed = region.getFlagBool("pvp");

    // Check custom container access
    boolean canOpenChest = region.canChest(player);

    // Modify a flag value programmatically
    region.setFlag(player, "chest", true);
}
```

---

## Retrieving Region Leaders and Members

Access region ownership and member lists:

```java
Region region = RegionHelper.getRegion(player);

if (region != null) {
    // List of leaders
    for (String leaderUuid : region.getLeadersUUIDs()) {
        // Handle leader UUID
    }

    // List of members
    for (String memberUuid : region.getMembersUUIDs()) {
        // Handle member UUID
    }

    // Check specific player rank
    boolean isLeader = region.isLeader(player);
    boolean isAdmin = region.isAdmin(player);
}
```

---

For complete API method definitions, explore the official [RedProtectAPI source on GitHub](https://github.com/FabioZumbi12/RedProtect/blob/master/RedProtect-Spigot/src/main/java/br/net/fabiozumbi12/RedProtect/Bukkit/API/RedProtectAPI.java).