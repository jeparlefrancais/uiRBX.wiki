### [Create](https://github.com/jeparlefrancais/uiRBX/blob/master/src/UI/Utils/Create.lua)
##### Parameters: `string className`, `dictionary properties`
##### Return: [`Instance`](http://wiki.roblox.com/index.php?title=API:Class/Instance)
This function creates an object, and returns a function that take the dictionary and apply them to the object.

So it can be called like this:
```lua
local part = Create"Part"{
     Anchored = true,
     Position = Vector3.new(0, 10, 0),
     Transparency = .2
}
```