
This page describes the config for the generators.
** NOTE: The generator time customization for different tiers is currently unused, and therefore does NOT work.**

Each generator registered into the game MUST have a name. This can be generator1, generator2, Albert, etc. 
This allows the console to tell you where a configuration issue has occurred, if there are any.

![image](https://github.com/J-Talon/Bedwars/assets/94146034/b0485fda-c553-427e-9f6f-f9bf22280b16)


Each generator must have a location, as well as a boundary parameter. 
If you want to add a new generator into the game, add a comma after the current generator entry. Note that you should NOT put a comma after the entry
if it is the last entry in the list. Doing so will generate a jsonException in the console.


***
Type:
_The type of the generator. Accepts "Diamond" or "Emerald"_

Tier Speed:
_Currently Unused._

Boundaries:
_This defines the boundary around the generator where players should not be able to place/break blocks._
* From:
   x, y, z: the starting coordinate for the area.
* To:
   x, y, z: the ending coordinate for the area.
