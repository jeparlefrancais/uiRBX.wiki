To use the dialogs, require the [Dialogs](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/Dialogs.lua) module. You will then be able to call any dialogs in the [DialogClasses](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/DialogClasses).

Example:
```lua
local Dialogs = require(DialogModule)

local result = Dialogs.SelectFont('Select a Font')

if result then
     print('Font selected:', result)
end
```
Note that each call to a dialog yields until it gets an answer from the user.


