# Configuration

This page describes in detail each editable parameter in the `lua/autorun/config.lua` file. The default version of the config can be downloaded from [here](https://raw.githubusercontent.com/Wani4ka/GModQuests/dev/_src/lua/autorun/config.lua).

> In case you are stuck with config settings or something is broken, open an [Issue](https://github.com/Wani4ka/GModQuests/issues), and you will get help.

* [MapID](#mapid)
* [EnableFlashlight](#enableflashlight)
* [EnableDamage](#enabledamage)
* [EnableFallDamage](#enablefalldamage)
* [StripWeapons](#stripweapons)
* [PlayerWalkSpeed](#playerwalkspeed)
* [PlayerSlowWalkSpeed](#playerslowwalkspeed)
* [PlayerRunSpeed](#playerrunspeed)
* [PlayerClimbSpeed](#playerclimbspeed)
* [Name](#name)
* [Authors](#authors)
* [LocalePrefix](#localeprefix)
* [EnableLogs](#enablelogs)
* [ShowHealth](#showhealth)
* [TypesData](#typesdata)
* [surface.CreateFont](#surfacecreatefont)

## MapID

**Type**: `'string'`

**Value in the default version**: `'quest_postsoviet_yard'`

**Description**: The name of the map that the script comes with. If for some reason the game loads a map with a different name, the script will not work.


## EnableFlashlight

**Type**: `true` or `false`

**Value in the default version**: `false`

**Description**: If set to 'false`, players won't be able to turn on the flashlight.


## EnableDamage

**Type**: `true` or `false`

**Value in the default version**: `false`

**Description**: If set to 'false`, players won't receive any damage. The value `false` is recommended for maps where damage is not conceived according to the plot.


## EnableFallDamage

**Type**: `true` or `false`

**Value in the default version**: `false`

**Описание**: If set to 'false`, players won't receive damage from falling from a great height. Also disables the sound of breaking a leg when falling.


## StripWeapons

**Type**: `true` or `false`

**Value in the default version**: `true`

**Description**: If set to `true`, players won't receive the standard weapon issued by the game mode (for Sandbox, this is a physgun, gravity gun, toolgun, pistol, etc.)


## PlayerWalkSpeed

**Type**: number greater than `7`

**Value in the default version**: `100`

**Description**: The speed at which players will move if they don't hold down Alt, Shift or Ctrl. In Sandbox, this is equal to `200`.


## PlayerSlowWalkSpeed

**Type**: number greater than `7`

**Value in the default version**: `50`

**Description**: The speed at which players will move if they press Alt. In Sandbox, this is equal to `100`.


## PlayerRunSpeed

**Type**: number greater than `7`

**Value in the default version**: `160`

**Description**: The speed at which players will move if they press Shift. In Sandbox, this is equal to `400`.


## PlayerClimbSpeed

**Type**: number greater than `7`

**Value in the default version**: `50`

**Description**: The speed at which players will climb up/down the ladders. In Sandbox, this is equal to `200`.


## Name

**Type**: `'string'`

**Value in the default version**: `'Postsoviet Yard'`

**Description**: The human readable name of the card. It is shown in logs if they are [enabled](#EnableLogs).


## Authors

**Type**: `{'string list', 'split by comma', 'in curly brackets'}`

**Value in the default version**: `{'Yermak', 'MoreTeam'}`

**Description**: The authors of the map. Are displayed in logs if they are [enabled](#EnableLogs).


## LocalePrefix

**Type**: `'string'`

**Value in the default version**: `'ps'`

**Description**: A common string for all map localization keys. It should not end with a dot! The script puts the dot at the end on its own. See [Localization](https://github.com/Wani4ka/GModQuests/wiki/Localization-en-US).


## EnableLogs

**Type**: `true` or `false`

**Value in the default version**: `true`

**Description**: If set to `true`, then the previous lines of text sent by the map will be displayed instead of the scoreboard.


## ShowHealth

**Type**: `true` or `false`

**Value in the default version**: `false`

**Description**: If set to 'false`, the health indicator in the lower left corner will be hidden. The value `false` is recommended for maps where damage is not conceived according to the plot.


## TypesData

**Type**: `{[0] = {List ob objects}, [1] = {of Type structure}, [2] = {split by command}, [3] = {in curly brackets}}`

**Value in the default version**: `{[0] = {...}, [-1] = {...}, [2] = {...}}`

**Description**: See [Type structure](https://github.com/Wani4ka/GModQuests/wiki/Structure-en-US)


## surface.CreateFont

**Type**: a bunch of statements like `surface.CreateFont('fontName', {...})`

**Value in the default version**: `surface.CreateFont('postsoviet', {...})`

**Description**: Each type requires specifying the font name, which is passed as the first argument (for example, `postsoviet` in the standard version). The font parameters are specified in curly brackets: the font name from the file, size, fatness, whether to make it italic, whether to emphasize, etc. *Be sure to specify the string `extended = true` if at least one string in any localization has letters other than English*. It is recommended to make the size depend on the width of the screen. In the example, this is 1/50 of the screen width, i.e. `ScrW() / 50`. See [function description](https://wiki.facepunch.com/gmod/surface.CreateFont).