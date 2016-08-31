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

Example 2 - Changind a flag:

    Region r = getPlayerRegion(p);
    if (r != null){
        r.setFlag("chest",true); //allow others to access chests on region; 
    }

Example 3 - Allow or deny something if player can build:

    Region r = getPlayerRegion(p);
    if (r != null && r.canBuild(p)){
        //do something to allowed players
    }

Example 4 - Get the leaders:

    Region r = getPlayerRegion(p);
    //If in Online Mode, will return the UUIDs as string!
    List<String> leaders = r.getLeaders();