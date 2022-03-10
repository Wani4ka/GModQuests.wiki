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
	[0] = {
		startY = function(screenHeight)
			return screenHeight / 2
		end,
		color = Color(255, 255, 255),
		font = 'psoviet',
	},
	[-1] = {
		startY = function(screenHeight)
			return screenHeight / 1.4
		end,
		color = Color(255, 205, 0),
		font = 'psoviet',
	},
	[2] = {
		startY = function(screenHeight)
			return screenHeight / 2
		end,
		color = Color(255, 205, 0),
		font = 'psoviet',
	},
}
```

Let's analyze this section of the code in detail:
1. Message type *0*:
    * Messages of this type can be positioned no higher than the middle of the screen (`screenHeight / 2`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/47b7343ad89240693db8813e6037cdb0edfaca3f/white.svg)`255, 255, 255` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration#surfacecreatefont)) font called `psoviet`.
2. Message type *-1*:
    *  Messages of this type can be positioned no higher than ~71% of the screen, counting from the top (see [explanation](https://i.imgur.com/EVtqy7S.jpeg)) (`screenHeight / 1.4`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/17062ffcde2fae1078edc8e96a46b846433e968e/yellow.svg)`255, 205, 0` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration#surfacecreatefont)) font called `psoviet`.
3. Message type *2*:
    * Messages of this type can be positioned no higher than the middle of the screen (`screenHeight / 2`);
    * Messages of this type have a ![](https://gist.github.com/Wani4ka/3e6b22ef42890faa01797a8ac52bbe46/raw/17062ffcde2fae1078edc8e96a46b846433e968e/yellow.svg)`255, 205, 0` color in the RGB palette;
    * Messages of this type have ([defined below in the config](https://github.com/Wani4ka/GModQuests/wiki/Configuration#surfacecreatefont)) font called `psoviet`.

On the `quest_postsoviet_yard` map, the contents of newspapers, notes and letters have type *0*.
<details><summary>Photo</summary>
![](https://i.imgur.com/odzLJ87.jpg)

</details>

Phrases (or thoughts) of the main character have type *-1*.
<details><summary>Photo</summary>

![](https://i.imgur.com/CjblRnO.jpg)

</details>

A message from the authors after completing the quest has type *2*.
<details><summary>Фото</summary>

![](https://i.imgur.com/vmWPsSk.jpg)

</details>

## Создание нового типа сообщений
В конфиг вставьте следующий текст, заменив в нем выражения вида `Val1` на требуемые, согласно расшифровке ниже и в соответствии с примерами выше.

```lua
	[Val1] = {
		startY = function(screenHeight)
			return Val2
		end,
		color = Color(Val3, Val4, Val5),
		font = Val6,
	},
```

| Выражение | Значение | Формат |
|-----------|----------|--------|
| `Val1`    | Название типа сообщения | Число или строка в одинарных или двойных кавычках (например, `'thoughts'`)
| `Val2`    | Количество пикселей, которое нужно отступить сверху для отрисовки первого сообщения этого типа | Целое число или арифметическое выражение с использованием переменной `screenHeight` как размера экрана игрока (доступные операции: `+-/*`)
| `Val3`    | Значение красного канала в цвете шрифта | Число от *0* до *255*
| `Val4`    | Значение зеленого канала в цвете шрифта | Число от *0* до *255*
| `Val5`    | Значение синего канала в цвете шрифта | Число от *0* до *255*
| `Val6`    | Название шрифта (*шрифт должен быть зарегистрирован в конфиге [ниже](https://github.com/Wani4ka/GModQuests/wiki/Configuration#surfacecreatefont)!*) | Строка в одинарных или двойных кавычках (например, `'MyQuestFont'`)

## Замечания
1. Если отправить несколько текстов одного типа за раз, все они появятся один вслед за другим с промежутком `length / 20` (где `length` -- длительность сообщения), и с таким же промежутком исчезнут.
2. Строки одного типа располагаются на экране сверху вниз, начиная от заданного для их типа `startY`.
3. Если строка приходит в момент, когда еще отображаются другие строки того же типа, но некоторые уже исчезли, строка займет самое верхнее свободное к своему `startY` место.
4. При расположении строки не учитывают отображающиеся строки другого типа.