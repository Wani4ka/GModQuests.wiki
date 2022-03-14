# Working in Hammer
> It is assumed that the reader of this page has already read all the previous pages in the sidebar. If not, it's better to do it, otherwise questions will arise.

The scripts provide several entities that mappers can use in Hammer to work.

- [quest_text_toggleable](#quest_text_toggleable)
- [quest_text_timed](#quest_text_timed)
- [quest_config](#quest_config)

# quest_text_toggleable
When calling [ShowToActivator](#showtoactivator) or [ShowToEveryone](#showtoeveryone), this text will remain on the screen until it is hidden by a separate call to [HideFromActivator](#hidefromactivator) or [HideFromEveryone](#hidefromeveryone).

![example](https://user-images.githubusercontent.com/31739611/158085083-3e4740da-e234-48d4-b5c5-05129c416e27.gif)

In the example above, when the button is clicked, [ShowToEveryone](#showtoeveryone) is called for a certain `quest_text_toggleable`. However, the button does not press itself, for this you need to interact with it again. At the same time, when the button is pressed, [HideFromEveryone](#hidefromeveryone) is called at the same `quest_text_toggleable`.

* [Properties](#properties)
* [Spawnflags](#spawnflags)
* [Inputs](#inputs)

## Properties
- [Localization Keys](#localization-keys)
- [Fade in](#fade-in)
- [Multiline Fade-In Style](#multiline-fade-in-style)
- [Fade-In Delay](#fade-in-delay)
- [Fade out](#fade-out)
- [Multiline Fade-Out Style](#multiline-fade-out-style)
- [Fade-Out Delay](#fade-out-delay)
- [Type Name](#type-name)
- [Margin Left](#margin-left)
- [Margin Top](#margin-top)
- [Margin Right](#margin-right)
- [Margin Bottom](#margin-bottom)
- [Font Name](#font-name)
- [Font Size](#font-size)
- [Font Weight](#font-weight)
- [Horizontal Alignment of Lines](#horizontal-alignment-of-lines)
- [Text Color](#text-color)
  
### Localization Keys
**(Required)** Separated by commas, list the localization keys that you want to display on the screen. Each individual key will be output in a separate line. To insert an empty string, insert the token `[$nl]` instead of the key name.

Example of the correct value: `text_1_1,text_1_2,text_1_3,[$nl],text_1_4`

Let `MapConfig.LocalePrefix` be equal to `ps`. Then the following localization keys will be displayed on the screen:
```
ps.text_1_1
ps.text_1_2
ps.text_1_3

ps.text_1_4
```
They will be converted to their corresponding translations from the `.properties` localization files.

### Fade in
This floating-point number indicates the number of seconds during which lines of text will appear on the screen. Rows appear by increasing their opacity from *0* (full transparency) to *231* (of *255*). In particular, if you specify *0*, the lines will appear instantly.

### Multiline Fade-In Style
| Show all the lines simultaneously | Show next line after current line is fully shown |
|-----|-----|
| ![gif](https://user-images.githubusercontent.com/31739611/158081674-34778b01-b01e-4e10-a1c4-1608c81164cc.gif) | ![gif](https://user-images.githubusercontent.com/31739611/158081605-ae235e6b-e6d7-4c18-aa5e-fc0ba251a3ad.gif) |

### Fade-In Delay
If [Multiline Fade-In Style](#multiline-fade-in-style) is selected as "Show next line after current line is fully shown", you can set the time interval after which a new line will start appearing on the screen after the previous one has fully appeared.

### Fade out
This floating-point number indicates the number of seconds during which lines of text will hide from the screen. Rows hide by decreasing their opacity from *231* (of *255*) to *0* (full transparency). In particular, if you specify *0*, the lines will hide instantly.

### Multiline Fade-Out Style
| Hide all the lines simultaneously | Hide next line after current line is fully hidden |
|-----|-----|
| ![gif](https://user-images.githubusercontent.com/31739611/158082107-1578436f-0a88-49da-bce7-4a6e8b9f3453.gif) | ![gif](https://user-images.githubusercontent.com/31739611/158082040-52a6bdab-b2a8-4e4d-af83-939f477d8f2c.gif) |

### Fade-Out Delay
If [Multiline Fade-Out Style](#multiline-fade-out-style) is selected as "Hide next line after current line is fully hidden", you can set the time interval after which the new line will begin to hide from the screen after the previous one is completely hidden.

### Type Name
The name of the predefined in [config.lua](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#types-data) of the text type. Replaces all further properties of this entities.

---

The properties described below can be omitted if the correct [Type Name](#type-name) is set. However, if [Type Name](#type-name) is not specified, these properties are **required**.

### Margin Left
The number of pixels to move away from the left border of the screen to determine the horizontal position of the text lines.
<details><summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/31739611/158082791-8294e389-dd83-4bcb-a7bb-40327cc4788e.png)

</details>

You only need to specify an integer number of pixels. You can also specify a floating-point number from 0 to 1, and this number will be multiplied by the screen width to get a real indentation.

> ❗ You need to specify either [Margin Left](#margin-left) or [Margin Right](#margin-right). If you specify two values, the horizontal location is determined by **[Margin Right](#margin-right)**. If you do not specify either of these two values, the text will be at a distance of 0px from the left border.

### Margin Top
The number of pixels to move away from the top border of the screen to determine the vertical position of the text lines.
<details><summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/31739611/158083146-f0af2546-c3da-4eb6-a8e8-4718177679a2.png)

</details>

You only need to specify an integer number of pixels. You can also specify a floating-point number from 0 to 1, and this number will be multiplied by the screen height to get a real indentation.

> ❗ You need to specify either [Margin Top](#margin-top) or [Margin Bottom](#margin-bottom). If you specify two values, the vertical location is determined by **[Margin Bottom](#margin-bottom)**. If you do not specify either of these two values, the text will be at a distance of 0px from the top border.

### Margin Right
The number of pixels to move away from the right border of the screen to determine the horizontal position of the text lines.
<details><summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/31739611/158083338-6a40ac8a-b84b-4b4e-adf3-27f5f5095ed5.png)

</details>

You only need to specify an integer number of pixels. You can also specify a floating-point number from 0 to 1, and this number will be multiplied by the screen width to get a real indentation.

> ❗ You need to specify either [Margin Left](#margin-left) or [Margin Right](#margin-right). If you specify two values, the horizontal location is determined by **[Margin Right](#margin-right)**. If you do not specify either of these two values, the text will be at a distance of 0px from the left border.

### Margin Bottom
The number of pixels to move away from the bottom border of the screen to determine the vertical position of the text lines.
<details><summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/31739611/158083436-3e8ce3cd-dc56-4b1a-86a1-0932c08892f6.png)

</details>

You only need to specify an integer number of pixels. You can also specify a floating-point number from 0 to 1, and this number will be multiplied by the screen height to get a real indentation.

> ❗ You need to specify either [Margin Top](#margin-top) or [Margin Bottom](#margin-bottom). If you specify two values, the vertical location is determined by **[Margin Bottom](#margin-bottom)**. If you do not specify either of these two values, the text will be at a distance of 0px from the top border.

### Font Name
The name of the font in which you want to draw the text. **This is not the name of the font file** and **is not the font specified in [config.lua](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#surfacecreatefont)!** Instructions for finding the font name: https://wiki.facepunch.com/gmod/Finding_the_Font_Name

### Font Size
The font size equal to the desired height of the letters in pixels. If you specify a value from *0* to *1*, this number will be multiplied by the height of the screen to get the real size.

### Font Weight
An integer indicating the boldness of the font. The larger the number, the bolder the symbols, the smaller the number, the thinner the symbols.

### Horizontal Alignment of Lines
| Align left | Align center | Align right |
|-----|-----|-----|
| ![image](https://user-images.githubusercontent.com/31739611/158084348-864ea59d-8c1f-4b97-b0e2-ae1c200d6802.png) | ![image](https://user-images.githubusercontent.com/31739611/158084289-52381e02-0922-406a-99fa-b65928c2a3a4.png) | ![image](https://user-images.githubusercontent.com/31739611/158084249-4fd5422e-3fab-458d-aaae-8d4adce87f48.png)

\* The figures in this table contain internal padding, which will not actually be in the game. The size of the text area is determined exactly by the length of the largest line and the sum of the heights of all lines, taking into account the indentation of 5 pixels. Everything is accurate to the pixel.

### Text Color
The color of the lines in the format `R G B` format. Hammer's SmartEdit has a convenient color selection panel.

## Spawnflags
- [ ] **Add an underline to the font**
- [ ] **Make the font italic**
- [ ] **Add a strike through**

## Inputs
+ [ShowToActivator](#showtoactivator)
+ [ShowToEveryone](#showtoeveryone)
+ [HideFromActivator](#hidefromactivator)
+ [HideFromEveryone](#hidefromeveryone)

### ShowToActivator
Shows the text with the corresponding animation to the activator, that is, the one who started the current I/O chain. For example, Player A activates a trigger that presses a button, which presses another button, ..., which calls this Input. No matter how many elements in the chain are involved, the activator will be considered player A.

### ShowToEveryone
Shows the text with the corresponding animation to all players at the same time.

### HideFromActivator
Hides the text with the corresponding animation from the activator, that is, from the one who started the current I/O chain. For example, Player A activates a trigger that presses a button, which presses another button, ..., which calls this Input. No matter how many elements in the chain are involved, the activator will be considered player A.

### HideFromEveryone
Hides the text with the corresponding animation from all players at the same time.

# quest_text_timed
Has the same Properties, Spawnflags, and Inputs as [quest_text_toggleable](#quest_text_toggleable). It also has additional properties:

* [Properties](#properties-1)

## Properties
+ [Length](#length)
+ [Show in Logs](#show-in-logs)

### Length
This floating-point number indicates the number of seconds during which the lines of text will be fully visible. The countdown of this time begins for each row after it has been fully displayed (that is, the opacity becomes equal to *231*). After this time, the line itself will begin to disappear.

The text can be made to disappear before this time expires by calling [HideFromActivator](#hidefromactivator) or [HideFromEveryone](#hidefromeveryone).

### Show in Logs
If set to *Yes*, then when this text appears on the screen, it will also be output to the console and recorded in logs, provided that `MapConfig.EnableLogs` is set to `true`:
<details><summary>Photo</summary>

![](https://i.imgur.com/XiIqZuD.png)

</details>

# quest_config
This is quite a powerful tool that allows you to change or disable some of the default functions of Garry's Mod, both on a permanent basis and for a while under some conditions.

* [Additivity](#additivity)
* [Properties](#properties-2)
* [Inputs](#inputs-1)

## Additivity
This is a kind of preface, the purpose of which is to explain why, along with the usual "Enable/Disable" in logical values, there is also a third option, "Do not change".

Imagine a situation where with a single `quest_config` they changed the speed of walking, running, jumping height, and also disabled all damage (including fall damage) and hid the health indicator. At some point, for some reason, it was necessary, for example, to enable the activator to receive damage, as well as to show back the current health. The other parameters do not need to be overwritten. If the "Do not change" option did not exist, it would be unclear whether the mapper wants to change some value in the config or leave it as it is.

Thus, when the application of the specified config is called, the values that do not specify "Do not change" overwrite the values previously set for a specific player or for all players (depending on the Input called).

Among the properties there are also those that take numeric values. In them, "Do not change" means the value *-1*. That is, if you don't want to change the numeric value, then just leave *-1* in the corresponding property.

## Properties
+ [Apply on Map Load](#apply-on-map-load)
+ [Flashlight](#flashlight)
+ [Damage](#damage)
+ [Fall Damage](#fall-damage)
+ [Player Walk Speed](#player-walk-speed)
+ [Player Slow Walk Speed](#player-slow-walk-speed)
+ [Player Run Speed](#player-run-speed)
+ [Player Ladder Climb Speed](#player-ladder-climb-speed)
+ [Player Crouch Speed](#player-crouch-speed)
+ [Player Jump Power](#player-jump-power)
+ [Health Status](#health-status)

### Apply on Map Load
If set to *Yes*, then this config will be automatically applied to all players when loading the map. There is no need to make any additional Input calls for this (although it is not prohibited).

### Flashlight
If set to *No*, the player will not be able to use the flashlight.

### Damage
If set to *No*, the player will not receive any damage.

> ❗ To get rid of the unpleasant sound when falling, you also need to disable the fall damage using [Fall Damage](#fall-damage)

### Fall Damage
If set to *No*, the player will not receive damage from falling, and the sound of breaking a leg after falling from a great height will not be played.

### Player Walk Speed
Must be an integer. Denotes the player's normal walking speed. In Sandbox, the normal walking speed is *200*.

### Player Slow Walk Speed
Must be an integer. Denotes the player's slow walking speed. In Sandbox, the slow walking speed is *100*.

### Player Run Speed
Must be an integer. Denotes the player's running speed. In Sandbox, the running speed is *400*.

### Player Ladder Climb Speed
Must be an integer. Indicates the speed at which the player climbs ladders. In Sandbox, the speed of climbing stairs is *200*.

### Player Crouch Speed
It must be a number from *0* to *1* ([or -1](#additivity)), indicating the speed of the player's squatting movement. This number is multiplied by the player's normal walking speed to get the real speed. In Sandbox, the squatting speed is *0.3*.

### Player Jump Power
Must be an integer. Denotes the strength of the player's jump. In Sandbox, the player's jump force is *200*.

### Health Status
If set to *No*, the player will not see his health in the lower left corner.

## Inputs
+ [ApplyOnActivator](#applyonactivator)
+ [ApplyOnEveryone](#applyoneveryone)

### ApplyOnActivator
Applies changes made by this config on activator, that is, the one who started the current I/O chain. For example, Player A activates a trigger that presses a button, which presses another button, ..., which calls this Input. No matter how many elements in the chain are involved, the activator will be considered player A.

### ApplyOnEveryone
Applies changes made by this config on all players, including those who will join the game later.