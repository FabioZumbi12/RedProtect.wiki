RedProtect offer an API to easilly manage the regions, check for flags and player permissions. To start using the API you can import the RedProtect.jar as dependency. No maven atm.

You can check if the Redprotect is present and loaded using the code on your main class:

    public static boolean RedProtect;

    public MyPluginClass extends JavaPlugin {

        public void onEnable() {
            RedProtect = checkRP();
        }

        private boolean checkRP(){
        	Plugin pRP = Bukkit.getPluginManager().getPlugin("RedProtect");
        	if (pRP != null && pRP.isEnabled()){
        		return true;}
        	}
        	return false;}
        }
    }

With this we check if the RedProtect is installed and enabled. Now, you need to import the class **RedProtectAPI** to get the region, flags or add flags. 

Example 1 - Get the region the player is:

    public static Region getPlayerRegion(Player p){
        if (MyPluginClass.RedProtect){
             return RedProtectAPI.getRegion(p.getLocation());
        }
        return null;
    }
If theres no region on player location, the method will return **null**.