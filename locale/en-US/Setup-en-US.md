# Setup

Here is a step-by-step instruction on how to download scripts, install them in an addon and use them in Hammer.

## 1. Download the latest release from GitHub
Download link: https://github.com/Wani4ka/GModQuests/releases/

You need to download a file in the `.7z` format, this is the archive itself with the code.

![](https://i.imgur.com/EOmNozG.png)

To unpack the archive, you will need a program like WinRAR or 7-Zip. If you don't have one, download the latest version of 7-Zip [from the official website](https://www.7-zip.org/).

## 2. Unpack and place
Unpack the downloaded archive so that the `lua` folder from it gets into the addon folder. The structure of the addon should be as follows:

![](https://i.imgur.com/WeDmqQ8.png)

The `lua` folder from the archive and its contents (it may be different depending on the version) are highlighted in blue.

# Usage in Hammer
In the `lua` folder there is a file called `4wk_quests.fgd`. This is a description of the entities implemented in the script for Hammer. It is recommended to move this file to some other folder from the addon, since this file itself does not affect the gameplay with a ready-made addon.

To import .fgd file in Hammer, go to *Tools > Options... > Game Configurations*. In the *Game Data files* section, add a new file, find and select *4wk_quests.fgd*. After that, you can create an entity, specify one of the classes described on the ["Working in Hammer"](https://github.com/Wani4ka/GModQuests/wiki/Hammer-en-US) page, and thanks to the fgd file, Hammer will tell you which fields can be edited for this entity.

![](https://i.imgur.com/48JHzll.png)