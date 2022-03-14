# Type structure

When sending text to the player on the screen, you need to have quite a lot of additional information. What color should the text be? What font should you send it in? Where should it be located on the screen? Moreover, it is often required that these responses would be the same when sending another text. In order to avoid unnecessary repetitions when creating a map, the script has an architecture that provides for sending *the name of the type* of the message, instead of all these characteristics. The type can be represented as a kind of template or channel. This page describes in detail all the information about this structure.

## Examples of message types
When do you need to create a new message type?
1. When you want to send a text to another location other than other types
2. When you want to use a color that is not already used in other types
3. When you want to change the font of a message: use a different font, change its size, make it italicized or underlined.

If at least one of the points above is true, you need to create a new type of message.

### Example 1. The words of the main character
They can be located at the bottom of the screen, have a yellow color.

### Example 2. Thoughts of the main character
They can be located at the bottom of the screen (but slightly higher than the words), have a yellow color, italics.

### Example 3. Contents of notes
They can be located just below the cursor, have a white color, Times New Roman font.

### Default config
In the `lua/autorun/config.lua` file, find the line 'MapConfig.TypesData = {`. A list of all types of messages is registered here. In the standard config it looks like this:
```lua
MapConfig.TypesData = {
	['printedText'] = {
		margins = {
			top = 0.5,
			left = 0.5,
		},
		alignment = TEXT_ALIGN_CENTER,
		color = Color(255, 255, 255),
		font = 'wani4kaFont',
	},
	['mainCharacterThoughts'] = {
		margins = {
			top = 0.75,
			left = 0.5,
		},
		alignment = TEXT_ALIGN_CENTER,
		color = Color(255, 205, 0),
		font = 'wani4kaFont',
	},
	['messageFromAuthors'] = {
		margins = {
			top = 0.5,
			left = 0.5,
		},
		alignment = TEXT_ALIGN_CENTER,
		color = Color(255, 205, 0),
		font = 'wani4kaFont',
	},
}
```

Let's analyze this section of the code in detail:
1. Message type *printedText*:
    * Messages of this type can be positioned no higher than the middle of the screen (`margins.top = 0.5`);
    * Messages of this type are displayed horizontally in the middle of the screen (`margin.left = 0.5`);
    * Each line in messages of this type is horizontally centered (`alignment = TEXT_ALIGN_CENTER`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/47b7343ad89240693db8813e6037cdb0edfaca3f/white.svg)`255, 255, 255` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#surfacecreatefont)) font called `wani4kaFont`.
2. Message type *mainCharacterThoughts*:
    * Messages of this type can be positioned no higher than 75% of the screen, counting from the top (`margins.top = 0.75`, see [explanation](https://i.imgur.com/84nQCkq.jpeg));
    * Messages of this type are displayed horizontally in the middle of the screen (`margin.left = 0.5`);
    * Each line in messages of this type is horizontally centered (`alignment = TEXT_ALIGN_CENTER`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/17062ffcde2fae1078edc8e96a46b846433e968e/yellow.svg)`255, 205, 0` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#surfacecreatefont)) font called `wani4kaFont`.
3. Message type *messageFromAuthors*:
    * Messages of this type can be positioned no higher than the middle of the screen (`margins.top = 0.5`);
    * Messages of this type are displayed horizontally in the middle of the screen (`margin.left = 0.5`);
    * Each line in messages of this type is horizontally centered (`alignment = TEXT_ALIGN_CENTER`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/17062ffcde2fae1078edc8e96a46b846433e968e/yellow.svg)`255, 205, 0` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#surfacecreatefont)) font called `wani4kaFont`.

On the `quest_postsoviet_yard` map, the contents of newspapers, notes and letters have type *printedText*.
<details><summary>Photo</summary>
![](https://i.imgur.com/odzLJ87.jpg)

</details>

Phrases (or thoughts) of the main character have type *mainCharacterThoughts*.
<details><summary>Photo</summary>

![](https://i.imgur.com/CjblRnO.jpg)

</details>

A message from the authors after completing the quest has type *messageFromAuthors*.
<details><summary>Фото</summary>

![](https://i.imgur.com/vmWPsSk.jpg)

</details>

## Creating a new message type
Insert the following text into the config, replacing expressions like `Val1` with the required ones, according to the transcript below and in accordance with the examples above.

```lua
   ['Val1'] = {
       margins = {
           left = Val2_1,
           top = Val2_2,
           right = Val2_3,
           bottom = Val2_4,
       },
       alignment = Val3,
   	color = Color(Val4, Val5, Val6),
   	font = Val7,
   },
```

| Expression | Value | Format |
|------------|-------|--------|
| `Val1`     | Name of the message type | A string in single or double quotes (for example, `'thoughts'`)
| `Val2_1`   | The number of pixels that need to be offset from the left to display the text (see [illustration](https://user-images.githubusercontent.com/31739611/158082791-8294e389-dd83-4bcb-a7bb-40327cc4788e.png)) | If you specify a number from *0* to *1*, this value will be multiplied by the screen width. For the exact number of pixels, you need to specify a number greater than *1*
| `Val2_2`   | The number of pixels that need to be offset from the top to display the text (see [illustration](https://user-images.githubusercontent.com/31739611/158083146-f0af2546-c3da-4eb6-a8e8-4718177679a2.png)) | If you specify a number from *0* to *1*, this value will be multiplied by the screen height. For the exact number of pixels, you need to specify a number greater than *1*
| `Val2_3`   | The number of pixels that need to be offset from the right to display the text (see [illustration](https://user-images.githubusercontent.com/31739611/158083338-6a40ac8a-b84b-4b4e-adf3-27f5f5095ed5.png)) | If you specify a number from *0* to *1*, this value will be multiplied by the screen width. For the exact number of pixels, you need to specify a number greater than *1*
| `Val2_4`   | The number of pixels that need to be offset from the bottom to display the text (see [illustration](https://user-images.githubusercontent.com/31739611/158083436-3e8ce3cd-dc56-4b1a-86a1-0932c08892f6.png)) | If you specify a number from *0* to *1*, this value will be multiplied by the screen height. For the exact number of pixels, you need to specify a number greater than *1*
| `Val3`     | Line alignment method | `TEXT_ALIGN_LEFT` = Left alignment; `TEXT_ALIGN_CENTER` = Center alignment; `TEXT_ALIGN_RIGHT` = Right alignment
| `Val4`     | The value of the red channel in the font color | Number from *0* to *255*
| `Val5`     | The value of the green channel in the font color | Number from *0* to *255*
| `Val6`     | The value of the blue channel in the font color | Number from *0* to *255*
| `Val7`     | Font name (*the font must be registered in the config [below](https://github.com/Wani4ka/GModQuests/wiki/Configuration-en-US#surfacecreatefont)!*) | A string in single or double quotes (for example, `'MyQuestFont'`)

## Notes
1. In Hammer, you can send several lines separated by commas, and they will be neatly separated by a line break. However, when arranging the lines, other displayed lines are not taken into account, even if they have the same type. To avoid overlapping lines, carefully determine the duration of the display of lines in Hammer.
2. In the section "Creating a new message type" above, you must specify *at least one* margin. At the same time, no more than two indents are sufficient: one horizontal (*left* or *right*) and one vertical (*top* or *bottom*). If both *top* and *bottom* are specified, then the value of *bottom* will be taken into account when determining the position of the text. If both *left* and *right* are specified, then the value of *right* will be taken into account when determining the position of the text. Lines with unused margins should be removed (completely).