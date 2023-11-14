# Install BepInEx
> Note that this portion of the wiki only applies to manual installation. If you use [Thunderstore](https://thunderstore.io/), this isn't necessary.

First, you'll need to install BepInEx. Luckily, they have a great [guide](https://docs.bepinex.dev/articles/user_guide/installation/index.html) you can follow for this step!

The version of BepInEx you want to install is the x64 version. A direct link is [here](https://github.com/BepInEx/BepInEx/releases/download/v5.4.22/BepInEx_x64_5.4.22.0.zip).

You'll need to extract this zip file in the game's installation location. You can easily find this by going to steam, right clicking on the game, and pressing the following:

![image](https://github.com/LethalCompany/LethalCompanyModdingWiki/assets/89798523/73a974a5-e5f8-4457-a79b-2404a9fec42a)

Once BepInEx is installed, your Lethal Company folder should look something like this:
![image](https://github.com/LethalCompany/LethalCompanyModdingWiki/assets/89798523/4fe98054-a7b4-437d-a6d9-d59b45badadd)


# Where to install mods

First, open the Lethal Company folder again.

If you followed the previous step, you'll have a `BepInEx` folder here.

Go inside it, and then inside of the `plugins` folder. This is where you place mods. If you need a visual guide, the gif below shows you how to find it.

![explorer_k81saZoDQo](https://github.com/LethalCompany/LethalCompanyModdingWiki/assets/89798523/4299946c-8b29-4265-8128-011962dc7cd9)

You may want to make a shortcut to easily find this folder again.

# How to install a mod

Simply move the mod file (this is usally a `ModNameGoesHere.dll` file) into the `plugins` folder. You can see an example mod in the plugins folder in the gif from the previous step.

# How to disable a mod

If you want to disable, but not uninstall a mod, you have two options.
1. Rename the file from `ModNameGoesHere.dll` to `ModNameGoesHere.dll.disabled`. Simply do the inverse to re-enable the mod.
2. Move the mod outside of the `plugins` folder. We recommend making a folder named "disabledPlugins", or something similar to this.