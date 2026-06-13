## Initialization
```lua
local vehicleDistribution = require("YAPZLib/VehicleDistribution")
```
***
## Functions
```lua
vehicleDistribution.copy(vehicleDistribution) -- copies vehicle loot distribution table by name
```
> _[string]_ **vehicleDistribution**

returns _[table]_ **copy**
***
```lua
vehicleDistribution.find(vehicleDistribution, itemName, doJunk) -- doJunk - used to make function work for junk table
```
> _[string]_ **vehicleDistribution**

> _[string]_ **itemName**

> _[boolean]_ **doJunk**

returns _[boolean]_ **true** or **false**
***
```lua
vehicleDistribution.remove(vehicleDistribution, itemName, doJunk) -- doJunk - used to make function work for junk table
```
> _[string]_ **vehicleDistribution**

> _[string]_ **itemName**

> _[boolean]_ **doJunk**

returns **nil**
***
```lua
vehicleDistribution.add(vehicleDistribution, itemName, itemChance, doJunk) -- doJunk - used to make function work for junk table
```
> _[string]_ **vehicleDistribution**

> _[string]_ **itemName**

> _[number]_ **itemChance**

> _[boolean]_ **doJunk**

returns **nil**