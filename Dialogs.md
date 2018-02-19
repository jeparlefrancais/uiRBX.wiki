### How to use it
To use the dialogs, require the [Dialogs](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/Dialogs.lua) module. You will then be able to call any dialogs located in the [DialogClasses](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/DialogClasses) folder.

Example:
```lua
local Dialogs = require(DialogModule)

local result = Dialogs.SelectFont('Select a Font')

if result then
     print('Font selected:', result)
end
```
Note that each call to a dialog yields until it gets an answer from the user.

### How it works
For each module in the [DialogClasses](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/DialogClasses) folder, the main [Dialogs](https://github.com/jeparlefrancais/uiRBX/tree/master/src/Dialogs/Dialogs.lua) creates a function that prompts the dialog and yield until the user answer.

Each function:
 - Creates the dialog UI
 - Opens the background button to catch mouse clicks
 - Waits for the [`BindableEvent`](http://wiki.roblox.com/index.php?title=API:Class/BindableEvent) named `Result` to be fired (it is parented to the dialog UI)
 - Destroys the UI
 - Finally returns the result.
