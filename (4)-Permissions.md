## General permissions (not commands):
This is the nodes from "plugin.yml" inside RedProtect.jar.

- Using permissions groups you dont need to give single permissions.
- The permissions **redprotect.user** and **redprotect.flag.all** are given by default for all players (on Bukkit/Spigot version), then you **DONT NEED** to give this perms again for your players.
- The permission **redprotect.flag.special** allow access to all admin flags.
- The permission **redprotect.flag.admin** is the same as OP permissions.
- The permission **redprotect.* ** is already given to all OPs by default.
- The permission **redprotect.vip** and **redprotect.ranked** are only examples and is not recommended to you give this permissions group to players.

## Claim and Block limits:
Use this permissions to give different limit to your users:

**redprotect.limit.blocks.[limit]**  
**redprotect.limit.claim.[limit]**

Example:  
`redprotect.limit.blocks.10000`  
`redprotect.limit.claim.200`

You can see all permissions for all commands and groups here:
https://github.com/FabioZumbi12/RedProtect/blob/master/RedProtect-Spigot/src/main/resources/plugin.yml