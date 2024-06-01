# Plugins
This documentation provides an overview of how to create and configure plugins for VexHub using the provided code template. Each plugin consists of metadata and a collection of scripts with specific attributes and functionality.

## Plugin Table Structure
The plugin configuration is defined in a Lua table with the following structure:
```lua
local Table = {
	["PluginName"] = "", -- The name of the plugin you want to be
	["PluginLogo"] = "", -- The logo of the plugin you want to be (Only the image Id must be putted)
	["PluginCreator"] = "", -- Your name
	Scripts = {
		["ScriptName"] = { -- The name of your script you want to put in the plugin
			Owner = "V31nc", -- The owner of the script
			Description = "Hello World", -- Description
			GameId = 0, -- The game Id that the script is for (Leave 0 if the script is for every game)
			RigType = "Any", -- The RigType that the script is for (Choices: R6, R15, Any)
			Script = function()
				print("hello") -- This is where you put the script
			end,
		},
	}
}

return Table
```

## Fields
### Plugin Metadata
* `PluginName` (_string_): The name of your plugin.
* `PluginLogo` (_string_): The image ID for your plugin's logo.
* `PluginCreator` (_string_): Your name, as the creator of the plugin.

### Scripts
The `Scripts` table holds one or more scripts, each defined by a unique key (`ScriptName`) with the following fields:

* `Owner` (string): The owner or author of the script.
* `Description` (string): A brief description of what the script does.
* `GameId` (number): The ID of the game the script is designed for. Use `0` if the script is universal.
* `RigType` (string): Specifies the rig type the script is compatible with. Choices are `R6`, `R15`, or `Any`.
* `Script` (function): The actual script code to be executed.

## Example
Here is an example of how you might configure a plugin with one script:
```lua
local Table = {
	["PluginName"] = "MyFirstPlugin",
	["PluginLogo"] = "1234567890", -- Example image ID
	["PluginCreator"] = "JohnDoe",
	Scripts = {
		["GreetScript"] = {
			Owner = "JohnDoe",
			Description = "A simple greeting script",
			GameId = 0,
			RigType = "Any",
			Script = function()
				print("Hello, VexHub!")
			end,
		},
	}
}

return Table
```