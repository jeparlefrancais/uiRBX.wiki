### [CreateGui](https://github.com/jeparlefrancais/uiRBX/blob/master/src/UI/CreateGui.lua)
##### Parameters: [`PluginClass`](https://github.com/jeparlefrancais/uiRBX/blob/master/src/Plugin/Classes/PluginClass.lua)` pluginModel`
##### Return: [`ScreenGui`](http://wiki.roblox.com/index.php?title=API:Class/ScreenGui)
Creates the plugin UI with the given [`PluginClass`](https://github.com/jeparlefrancais/uiRBX/blob/master/src/Plugin/Classes/PluginClass.lua) object. It generates the [`Section`](https://github.com/jeparlefrancais/uiRBX/blob/master/src/Plugin/Classes/SectionClass.lua) and [`Action`](https://github.com/jeparlefrancais/uiRBX/blob/master/src/Plugin/Classes/ActionClass.lua) buttons.

The function generates the properties panel of the plugin and also connects some UI related events.