## Initialization
```lua
local vehicleUtis = require("YAPZLib/VehicleUtils")
```
***
## Functions
```lua
vehicleUtis.getVehicleZone(vehicle)
```
> _[BaseVehicle]_ **vehicle**

returns _[string]_ **zoneName**, _[VehicleZone]_ **zone**
***
```lua
vehicleUtis.checkChunk(vehicle) -- checks if chunk with vehicle is loaded and new
```
> _[BaseVehicle]_ **vehicle**

returns _[boolean]_ **true** or **false**
***
```lua
vehicleUtis.removePartWithNested(vehicle, part, maxAmount) -- removes vehicle part with all other nested parts or with specific amount of nested part
```
> _[BaseVehicle]_ **vehicle**

> _[VehiclePart]_ **part**

> _[integer]_ **maxAmount**

returns _[table]_ **removedParts**
***
```lua
vehicleUtis.removeParts(vehicle, chance, percent) -- removes vehicle parts | chance - chance to start removing parts | percent - amount of parts to remove
```
> _[BaseVehicle]_ **vehicle**

> _[number]_ **chance**

> _[number]_ **percent**

returns **nil**
***
```lua
vehicleUtis.setBatteryCharge(vehicle, charge)
```
> _[BaseVehicle]_ **vehicle**

> _[number]_ **charge**

returns **nil**
***
```lua
vehicleUtis.getOverallCondition(vehicle, charge) -- returns durability of all parts displayable in Mechanics UI
```
> _[BaseVehicle]_ **vehicle**

returns _[number]_ **overallCondition**
***
```lua
vehicleUtis.rotate(vehicle, angle)
```
> _[BaseVehicle]_ **vehicle**

> _[number]_ **angle**

returns **nil**
***
```lua
vehicleUtis.flip(vehicle) -- flips vehicle on roof
```
> _[BaseVehicle]_ **vehicle**

returns **nil**
***
```lua
vehicleUtis.getSquaresInRadius(vehicle, radius)
```
> _[BaseVehicle]_ **vehicle**

> _[number]_ **radius**

returns _[table]_ **squares**
***
```lua
vehicleUtis.isVanilla(vehicle)
```
> _[BaseVehicle]_ **vehicle** or _[string]_ **vehicleName**

returns _[boolean]_ **true** or **false**
***
```lua
vehicleUtis.getInstalledParts(vehicle) -- returns table with all installed uninstallable parts, that can be displayed in Mechanics UI
```
> _[BaseVehicle]_ **vehicle**

returns _[table]_ **parts**
***
```lua
vehicleUtis.checkTrailerIsAllowed(vehicle, trailer)
```
> _[BaseVehicle]_ **vehicle** or _[string]_ **vehicleName**

> _[BaseVehicle]_ **trailer** or _[string]_ **trailerName**

returns _[boolean]_ **false** or _[VehicleScript]_ **trailerScript**