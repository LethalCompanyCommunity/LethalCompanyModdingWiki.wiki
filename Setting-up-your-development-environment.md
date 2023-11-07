# Setting up your development environment

Before you can start modding, you'll need some tools to actually create mods. Luckily, all of these are **available for free**. There exist some paid options we will cover, but those are primarily aimed at existing developers who already have licenses for these tools. This guide is roughly based on some parts of the [BepInEx setup guide](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html), and you can also follow that one if it's clearer.

## .Net SDK
An SDK (=Software Development Kit) is a system that allows you to turn your code into something that your PC can run. It is used by other tools, and you'll generally not interact with it directly.

You'll want to download and install the latest recommended version from [this](https://dotnet.microsoft.com/en-us/download) page. It'll look something like this:
[![image](https://github.com/LethalCompany/LethalCompanyModdingWiki/assets/89798523/6cbfe6ac-bc13-4566-a458-f432061f9393)](https://dotnet.microsoft.com/en-us/download)


## IDE
By far the most important tool in a programmer's toolbox is an IDE (=integrated development environment). For now, the definition of an "overengineered text editor" will suffice. Through an IDE, you can edit code far more efficiently, since it offers features such as:
- Syntax highlighting
- Compiling
- Code completion
- Integrated tools (version control, linting, etc...)
- Debugging

You might wonder why some of these are important, and that falls outside of the scope of this wiki, but rest assured they're essential and will save you a lot of headaches. Do *not* try and create mods in a simple text editor such as notepad. Technically, you can do this, but there's no reason for it beyond masochism.

For IDE's, we recommend one of the following free options:
- [Visual Studio](https://visualstudio.microsoft.com/) -- **Recommended** -- An all-in-one package. Slightly more complicated, but comes with more features.
- [Visual Studio Code](https://code.visualstudio.com/) -- A more lightweight package.

If you have access to a Jetbrains License, we recommend the following paid option:
- [Rider](https://www.jetbrains.com/rider/) -- **Recommended** (The author of this article uses it himself) -- An all-in-one package. Comparable to Visual Studio. Has a built-in decompiler, which can save some time.

## Decompiler
A decompiler allows you to decompile an existing program. This is technical terminology that can roughly be translated to "it allows you to peek behind the curtain and see what the code of a program looks like". Why is this important, you may ask? Well, if we're going to mod a game, we first need to know *what* to mod. Do we want to reduce the price of items? We'll need to know in what part of the code items are displayed and sold to the player. Do we want to add a weather condition? We'll need to know in what parts of the code the game handles and spawns weather.

We recommend one (or both) of two free options:
- [dnSpy](https://github.com/dnSpy/dnSpy)
- [ILSpy](https://github.com/icsharpcode/ILSpy)

If you have access to a Jetbrains License, we recommend the following paid option:
- [Rider](https://www.jetbrains.com/rider/) -- As mentioned previously, this IDE has a built-in decompiler. This can save you some time. Note that the above two tools can apparently be integrated into Visual Studio, though the author has no experience with this.

## Unity Explorer
TODO

## BepInEx
https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html
TODO

## Additional optional tools
There are a number of BepInEx plugins and tools that might be useful as you get more experienced with modding. The BepInEx devs have helpfully listed them [here](https://docs.bepinex.dev/articles/dev_guide/dev_tools.html).