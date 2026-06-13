## Initialization
```lua
local vehicleZone = require("YAPZLib/VehicleZone")
```
***
## Functions
```lua
vehicleZone.changeName(zoneX, zoneY, zoneZ, newName, doModdedCheck) -- doModdedCheck - used to stop function if cell is loaded by map mods
```
> _[number]_ **zoneX**

> _[number]_ **zoneY**

> _[number]_ **zoneZ**

> _[string]_ **newName**

> _[boolean]_ **doModdedCheck**

returns **nil**
***
```lua
vehicleZone.changePosition(zoneX, zoneY, zoneZ, newX, newY, doModdedCheck) -- doModdedCheck - used to stop function if cell is loaded by map mods
```
> _[number]_ **zoneX**

> _[number]_ **zoneY**

> _[number]_ **zoneZ**

> _[number]_ **newX**

> _[number]_ **newY**

> _[boolean]_ **doModdedCheck**

returns **nil**
***
```lua
vehicleZone.changeSize(zoneX, zoneY, zoneZ, newWidth, newHeight, doModdedCheck) -- doModdedCheck - used to stop function if cell is loaded by map mods
```
> _[number]_ **zoneX**

> _[number]_ **zoneY**

> _[number]_ **zoneZ**

> _[integer]_ **newWidth**

> _[integer]_ **newHeight**

> _[boolean]_ **doModdedCheck**

returns **nil**
***
```lua
vehicleZone.remove(zoneX, zoneY, zoneZ)
```
> _[number]_ **zoneX**

> _[number]_ **zoneY**

> _[number]_ **zoneZ**

returns **nil**
***
```lua
vehicleZone.register(zoneObjs, doModdedCheck) -- doModdedCheck - used to stop function if cell is loaded by map mods

-- zoneObjs example

zoneObjs = {
    { name = "bad", type = "ParkingStall", x = 10608, y = 9403, z = 0, width = 4, height = 3, properties = { Direction = "W" } },
    { name = "farm", type = "ParkingStall", x = 10832, y = 9060, z = 0, width = 3, height = 5, properties = { Direction = "S", FaceDirection = true } },
}
```
> _[table]_ **zoneObjs**

> _[boolean]_ **doModdedCheck**

returns **nil**
