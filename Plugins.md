# **How to create a Plugin in VexHub?**

Step 1: Copy this Table as reference

`local Table = {`
	`["PluginName"] = "", -- The name of the plugin you want to be`
	`["PluginLogo"] = "", -- The logo of the plugin you want to be (Only the image Id must be putted)`
	`["PluginCreator"] = "", -- Your name`
	`Scripts = {`
		`["ScriptName"] = { -- The name of your script you want to put in the plugin`
			`Owner = "V31nc", -- The owner of the script`
			`Description = "Hello World", -- Description`
			`GameId = 0, -- The game Id that the script is for (Leave 0 if the script is for every game)`
			`RigType = "Any", -- The RigType that the script is for (Choises: R6, R15, Any)`
			`Script = function()`
				`print("hello") -- This is where you put the script`
			`end,`
		`},`
	`}`
`}`

`return Table`