# Configuration

This page describes in detail each editable parameter in the `lua/autorun/config.lua` file. The default version of the config can be downloaded from [here](https://raw.githubusercontent.com/Wani4ka/GModQuests/dev/_src/lua/autorun/config.lua).

> In case you are stuck with config settings or something is broken, open an [Issue](https://github.com/Wani4ka/GModQuests/issues), and you will get help.

- [Configuration](#configuration)
	- [MapID](#mapid)
	- [ShutUp](#shutup)
	- [EnableNoclip](#enablenoclip)
	- [StripWeapons](#stripweapons)
	- [Name](#name)
	- [Authors](#authors)
	- [LocalePrefix](#localeprefix)
	- [EnableLogs](#enablelogs)
	- [TypesData](#typesdata)
	- [surface.CreateFont](#surfacecreatefont)

## MapID

**Type**: `'string'`

**Value in the default version**: `'wanichka_quest'`

**Description**: The name of the map that the script comes with. If for some reason the game loads a map with a different name, the script will not work.


## ShutUp

**Type**: `true` or `false`

**Value in the default version**: `false`

**Description**: If set to `false`, the scripts will display an error message in case of incorrect configuration of any `quest_text` when it is activated. If the value is `true`, error messages will not be displayed, but an incorrectly configured `quest_text` will also not respond to inputs in any way. It is recommended to set it to `false` during development and testing, and replace it with `true` when released.


## EnableNoclip

**Type**: `true` or `false`

**Value in the default version**: `true`

**Description**: If set to `false`, the scripts will block noclip from all players, even if other addons allow to turn it on


## StripWeapons

**Type**: `true` or `false`

**Value in the default version**: `true`

**Description**: If set to `true`, players won't receive the standard weapon issued by the game mode (for Sandbox, this is a physgun, gravity gun, toolgun, pistol, etc.)


## Name

**Type**: `'string'`

**Value in the default version**: `'Sample Wani4ka Quest'`

**Description**: The human readable name of the card. It is shown in logs if they are [enabled](#EnableLogs).


## Authors

**Type**: `{'string list', 'split by comma', 'in curly brackets'}`

**Value in the default version**: `{'Yermak'}`

**Description**: The authors of the map. Are displayed in logs if they are [enabled](#EnableLogs).


## LocalePrefix

**Type**: `'string'`

**Value in the default version**: `'ps'`

**Description**: A common string for all map localization keys. It should not end with a dot! The script puts the dot at the end on its own. See [Localization](https://github.com/Wani4ka/GModQuests/wiki/Localization-en-US).


## EnableLogs

**Type**: `true` or `false`

**Value in the default version**: `true`

**Description**: If set to `true`, then the previous lines of text sent by the map will be displayed instead of the scoreboard.


## TypesData

**Type**: `{['printedText'] = {List of objects}, ['mainCharacterThoughts'] = {of Type structure}, ['messageFromAuthors'] = {split by command}, ['easterEgg'] = {in curly brackets}}`

**Value in the default version**: `{['printedText'] = {...}, ['mainCharacterThoughts'] = {...}, ['messageFromAuthors'] = {...}}`

**Description**: See [Type structure](https://github.com/Wani4ka/GModQuests/wiki/Structure-en-US)


## surface.CreateFont

**Type**: a bunch of statements like `surface.CreateFont('fontName', {...})`

**Value in the default version**: `surface.CreateFont('wani4kaFont', {...})`

**Description**: Each type requires specifying the font name, which is passed as the first argument (for example, `wani4kaFont` in the default version). The font parameters are specified in curly brackets: the font name from the file, size, fatness, whether to make it italic, whether to emphasize, etc. *Be sure to specify the string `extended = true` if at least one string in any localization has letters other than English*. It is recommended to make the size depend on the height of the screen. In the example, this is 1/28 of the screen height, i.e. `ScrH() / 28`. See [function description](https://wiki.facepunch.com/gmod/surface.CreateFont).