## Initialization
```lua
local RWBase = require("YAPZLib/RWBase")
```
***
## Main functions
```lua
RWBase:derive(__type)
```
> _[string]_ **__type**

returns table that can use following functions
***
```lua
RWBase:getSquare(offsetX, offsetY, z)
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **z**

returns _[IsoGridSquare]_ **square**
***
```lua
RWBase:addVehicle(name, offsetX, offsetY, dirAngle, skinIndex, zoneName, doFlipped) -- zoneName - this is a thing created just in case some mods may use vehicle:getZone()
```
> _[string / table]_ **name**

> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **dirAngle** - optional

> _[integer / table]_ **skinIndex** - optional

> _[string]_ **zoneName** - optional

> _[boolean]_ **doFlipped** - optional

returns _[BaseVehicle]_ **vehicle**
***
```lua
RWBase:addTrailer(name, vehicle, offset, skinIndex)
```
> _[string / table]_ **name**

> _[BaseVehicle]_ **vehicle**

> _[number]_ **offset**

> _[integer / table]_ **skinIndex** - optional

returns **nil**
***
```lua
RWBase:addZombiesOnVehicle(vehicle, totalZombies, outfit, femaleChance, doNotSpawnKey) -- doNotSpawnKey - prevents key spawning of given vehicle in added zombies
```
> _[BaseVehicle]_ **vehicle**

> _[integer]_ **totalZombies**

> _[string]_ **outfit**

> _[number]_ **femaleChance** - optional

> _[boolean]_ **doNotSpawnKey** - optional

returns _[table]_ **zombies**
***
```lua
RWBase:setAttachedItem(zombie, location, item, ensureItem)
```
> _[IsoZombie]_ **zombie**

> _[string]_ **location**

> _[string]_ **item**

> _[string / list]_ **ensureItem** - optional

returns **nil**
***
```lua
RWBase:addBloodSplat(offsetX, offsetY, z, num)
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **z**

> _[integer]_ **num**

returns **nil**
***
```lua
RWBase:addTileObject(offsetX, offsetY, z, obj, clear, dirt, inputSquare) -- inputSquare - allows to use already received square
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **z**

> _[IsoObject]_ **obj**

> _[boolean]_ **clear** - optional

> _[boolean]_ **dirt** - optional

> _[IsoGridSquare]_ **inputSquare** - optional

returns _[IsoObject]_ **obj**
***
```lua
RWBase:addTileObjectBySpriteName(offsetX, offsetY, z, spriteName, clear, dirt)
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **z**

> _[string]_ **spriteName**

> _[boolean]_ **clear** - optional

> _[boolean]_ **dirt** - optional

returns _[IsoObject]_ **obj**
***
```lua
RWBase:addFloor(offsetX, offsetY, z, spriteName)
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

> _[number]_ **z**

> _[string]_ **spriteName**

returns _[IsoObject]_ **floor**
***
## Utility functions
```lua
RWBase.getVehicleFromZone(zoneName, exclude, fromChances) -- returns random vehicle name from zone distribution table | exlude - used to not recieve some vehicles | fromChances - used to get vehicle based on spawn chances
```
> _[string]_ **zoneName**

> _[string / table]_ **exclude**

> _[boolean]_ **fromChances**

returns _[string]_ **vehicleName**
***
```lua
RWBase.getAllowedTrailerFromZone(vehicleName, zoneName, exclude, fromChances) -- works like previous function, but returns name of trailer that can be attached to certain vehicle
```
> _[string]_ **vehicleName**

> _[string]_ **zoneName**

> _[string / table]_ **exclude**

> _[boolean]_ **fromChances**

returns _[string]_ **trailerName**
***
```lua
RWBase.cleanSquareForStory(square)
```
> _[IsoGridSquare]_ **square**

returns **nil**
***
```lua
RWBase:isTimeValid()
```

returns _[boolean]_ **true** or **false**
***
```lua
RWBase:calcAngle(angle)
```
> _[number]_ **angle**

returns _[number]_ **angle**
***
```lua
RWBase:calcOffset(offsetX, offsetY)
```
> _[number]_ **offsetX**

> _[number]_ **offsetY**

returns _[number]_ **offsetX**, _[number]_ **offsetY**
***
```lua
RWBase:roundSqCoord(coord)
```
> _[number]_ **coord**

returns _[number]_ **coord**