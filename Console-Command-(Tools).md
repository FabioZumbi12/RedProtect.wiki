= - Command Tools =

This commands are for administration, management and testes in a RedProtected server. This commands need to be used from console or with the "redprotect.admin" permission.

|**Command**|**Description**|
|---|---|
|/rp debug-item|Prints the material name on chat to use on redprotect configurations|
|/rp reset-uuids|Update and reset player UUIDs based on Mojang (if in online mode) or on players offline uuids|
|/rp test-uuid [player name]|Test the player uuid to compare Mojang uuid and server uuid|
|/rp clear-kicks|Reset all actual player kicks timings|
|/rp single-to-files|Convert single region database to one regions per file|
|/rp files-to-single|Convert region files to all regions be on one file by world|
|/rp fileToMysql|Convert file database to Mysql. Mysql settings need to be setup on config before use this command|
|/rp mysqlToFile|Convert Mysql database to files|
|/rp gpTorp|Convert regions from GriefPrevention to redprotect|
|/rp mychunktorp|Convert regions from MyChunk to redprotect|
|/rp wgtorp|Convert regions from WorldGuard to redprotect|
|/rp list-all|Prints all regions on console|
|/rp load-all|Overwrite all regions with the saved regions from disk|
|/rp save-all|Save all regions to disk|
|/rp reload|Disable and re-enable redprotect|
|/rp reload-config|Reload only config files from disk|