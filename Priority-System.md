Priority system allow players to create villages, communities, cities or big regions with other regions inside to define priorities, effects, flags, game mode and etc.

The priority system its easy to use:

## The basic
* _Main region is the lower priority (bigger regions);_
* _Children regions is the high priority (little regions inside that bigger);_

## Limit Blocks Summary
The priorities are auto assigned based on region sizes.

## Normal Areas Getting Block Limits
Single regions are always high priority.  
![](http://image.prntscr.com/image/19596c0883ba4be68157d9fd35a5f9e2.jpeg)

## Main and Child NOT Getting Block Limits
In this case, te child region don't block discounted from player block limits. The main region need to be the same leader, otherwise will discount both block limits.  
![](http://image.prntscr.com/image/a16ab7bee25145d6acd2bab8eb66826e.jpeg)

## Main and Child Getting Regions Limits
If the region is partially inside other region, will discount the full area and not partially.  
![](http://image.prntscr.com/image/6e8e7dd574894518ab27443d12641607.jpeg)

1. Regions inside other regions don't discount the block values of player limits.
1. When you create a region, the priority is automatic assigned to 0(zero).
1. If you is creating a region inside other (child region), your new region will get positive priority.
1. Positive PRIORITY will give the player all effects from this child region, ignoring all flags from main region, including allow to build, break and all as same of single region.
1. If you is creating a region surrounding other your region (base region or main), your new region will get negative priority.
1. Negative PRIORITY will leave the effect flags to the child regions, and if the player isn't under child region, will get the effects from main region.
1. If you give Admin to a player in a child region, and you is an Leader on main region, this player can't remove you as Leader from that child region. This is for security, or if that player don't enter anymore on server.
1. **The Leader of main region is considered the Mayor of the city and have control over all regions under your main region.**