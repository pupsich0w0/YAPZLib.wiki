## Initialization
```lua
local utils = require("YAPZLib/Utils")
```
***
## Functions
```lua
utils.debugLog(_log) -- prints log only if debug is enabled
```
> _[sting]_ **_log**

returns **nil**
***
```lua
utils.checkArgs(...) -- checks incoming argumets | 1.Argument 2.Type/Class 3.NilCheck

-- usage example

local function(self, vehicle, x, y, vehicleName, skin)
    local types = utils.checkArgs(
        self, "ISReplaceVehicle", true, -- supports metatable types defined in table.Type
        vehicle, "BaseVehicle", true, -- supports Java-classes
        x, "number", false, -- value can be nil, so there is no need to check it
        y, "number", false, -- same
        vehicleName, "string | list", true, -- supports several classes
        skin, "integer", false - only integer numbers
    )
    if not types then return end
    
    if types[5] == string then -- vehicleName type
        ...
    end
end

-- or just

if not utils.checkArgs(
    vehicle, "BaseVehicle", true,
    x, "number", false,
    y, "number", false
) then return end
```

returns _[boolean]_ **false** or table **types**

Usable Lua-types:
* _"nil"_ - used to skip type/class check
* _"function"_
* _"string"_
* _"boolean"_
* _"integer"_
* _"number"_ - all numbers, float and integer
* _"list"_ - table [i] = value
* _"map"_ - table [key] = value
* _"table"_ - any table
***
```lua
utils.formatCamelCase(str) -- converts strings like "okakOkak" to "okak Okak"
```
> _[sting]_ **str**

returns _[sting]_ **formattedString**
***
```lua
utils.tableIsEmpty(tab)
```
> _[table]_ **tab**

returns _[boolean]_ **true** or **false**
***
```lua
utils.copyTable(tab)
```
> _[table]_ **tab**

returns _[table]_ **copy**
***
```lua
utils.clearTable(tab)
```
> _[table]_ **tab**

returns **nil**
***
```lua
utils.getGlobalObject(name) -- returns objects from global environment
```
> _[string]_ **name**

returns _G[field_1][...][field_n][finalObject] if **name** type of "field_1.[...].field_n.finalObject" or _G[name]
***
```lua
utils.invertAngle(angle)
```
> _[number]_ **angle**

returns _[number]_ **invertedAngle**
***
```lua
utils.getSquaresInRadius(posx, posy, z, radius)
```
> _[integer]_ **posx**

> _[integer]_ **posy**

> _[integer]_ **z**

> _[integer]_ **radius**

returns _[table]_ **squares**
***
```lua
utils.delay(func, ticks, ...) -- delays function on certain amout of ticks | ... - arguments of delayed function

-- usage example

utils.delay(function(var1, var2)
    ...
end, 3, var1, var2) -- 3 ticks delay

-- or

local f = function()
    ...
end

utils.delay(f, 1)
```
> _[function]_ **func**

> _[integer]_ **ticks**

returns **nil**
***
```lua
utils.cellIsModded(cellX, cellY) -- check if cell is loaded by map mod
```
> _[integer]_ **cellX**

> _[integer]_ **cellX**

returns _[boolean]_ **true** or **false**
***
```lua
utils.cellIsModded(x, y) -- returns cell coordinates from usual
```
> _[number]_ **x**

> _[number]_ **y**

returns _[integer]_ **cellX**, _[integer]_ **cellY**
***
```lua
utils.clearContainer(container)
```
> _[ItemContainer]_ **container**

returns **nil**
***
```lua
utils.refillContainer(obj, roomName, containerType, procName, junk)
```
> _[IsoObject]_ **obj**

> _[string]_ **roomName**

> _[string]_ **containerType**

> _[string]_ **procName**

> _[boolean]_ **junk**

returns **nil**