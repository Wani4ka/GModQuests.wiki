# Frequently Asked Questions
Some questions are actually not asked so often, but just in case they are already defined here.

## ❓ Why is the source code compressed?

💬 Obviously to reduce its size. You can easily download the repository instead of the archive from the release via the corresponding button on GitHub and put _src/lua in your addon. However, the compressed code weighs about 20% less than the original one.

Also, compressed code is much harder to edit, which will hint that if the mapper wants to make changes to the code, then they should
1. have knowledge in lua (otherwise it is very easy to break something and blame the developer for it)
2. contribute for everyone

If you have an idea for a new feature, or you have found a bug, describe it in [Issues](https://github.com/Wani4ka/GModQuests/issues). If you are ready to implement this feature or fix the bug yourself, create a fork of the repository, commit the changes, and then create a [pull request](https://github.com/Wani4ka/GModQuests/pulls) in the original repository.

## ❓ Is it possible to compress the config?

💬 The easiest way is to do it manually:
1. Erase all entries like `--some text here` (in VSCode they are highlighted in green)
2. Remove all empty lines

This will be quite enough to edit the config when required, and the file size will already decrease. If you are a tryharder, you can use [online tools](https://mother.in/lua-minifier), but editing the config will then be harder.

## ❓ How are empty lines placed in the message history?
💬 An empty line appears when the last message of any type that the player received on the screen disappeared more than three seconds ago. This is done so that the narrative does not merge into one wall of text, and it is possible to understand where the last heard dialogue or action begins.