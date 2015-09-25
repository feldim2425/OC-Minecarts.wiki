This component is automatically added if you place a computer cart and it provides all functions to controll the break and the engine.
The component is called "computercart" in the component list.

Lua functions:
* `setBreak(boolean):boolean, string` enables / disables the break and returns the new mode and a string if it failed.
* `getBreak():boolean` returns true if the break is disabled.
* `getEngineSpeed():number` returns the current speed of the engine.
* `getCartSpeed():number` returns the current speed of the cart.
* `setEngineSpeed(number):number` set the speed of the engine 0.0 is off, returns the new speed.
* `getMaxSpeed():number` get the max. speed of the cart (not of the rail normal rails can 0.4).
* `setLightColor(number)` set the color of the light.(0xRRGGBB) example.: 0xFFFFFF(while) 0xFF0000(red)
* `getLightColor():number` get the color of the light.
* `rotate()` rotate the cart by 180 degrees