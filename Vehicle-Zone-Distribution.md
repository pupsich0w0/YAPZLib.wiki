## Initialization
```lua
local vehicleZoneDistribution = require("YAPZLib/VehicleZoneDistribution")
```
***
## Functions
```lua
vehicleZoneDistribution.addToSpawnZone(vehicleName, zoneName, skinIndex, chance, _require) -- _require - used to require spawnList file (for modded cars)
```
> _[string]_ **vehicle**

> _[string]_ **zoneName**

> _[integer]_ **skinIndex**

> _[number]_ **chance**

> _[string]_ **_require**

returns **nil**
***
```lua
vehicleZoneDistribution.clearSpawnZones(vehicleNamePlusRequire, vanillaOnly) -- vanillaOnly - used to remove vehicle from vanilla zones only

-- vehicleNamePlusRequire example

vehicleNamePlusRequire = {
    ["Base.67commandoPolice"] = "67commandoSpawnList",
    ["Base.69camaroRS"] = "nil", -- let's say for this car we don't need to load file
    ["Base.CarNormal"] = "nil", -- vanilla car
}
```
> _[table]_ **vehicleNamePlusRequire**

> _[boolean]_ **vanillaOnly**

returns **nil**
***
```lua
vehicleZoneDistribution.removeFromSpawnZone(vehicleNamePlusRequire, zoneName)
```
> _[table]_ **vehicleNamePlusRequire**

> _[string]_ **zoneName**

returns **nil**
***
```lua
vehicleZoneDistribution.copy(zoneName) -- copies vehicle zone distribution table by name
```
> _[string]_ **zoneName**

returns _[table]_ **copy**