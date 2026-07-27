The installation and running instructions can be found on the [Github homepage](https://github.com/utwente-fmt/vercors) of this project.

Alternatively, you can also try VerCors online [here](https://vercors.ewi.utwente.nl/try_online/). Most code blocks from this tutorial are also verifiable from the browser.

# Syntax highlighting

When writing a program in PVL, the Prototypal Verification Language of VerCors, syntax highlighting can be obtained in the following way:

VerCors provides syntax highlighting support for PVL in [TextMate 2](https://macromates.com/download) (MacOS X) and [Sublime Text](https://www.sublimetext.com) (Linux and Windows) as a TextMate Bundle. The bundle is located at `./util/VercorsPVL.tmbundle`. On MacOS X for TextMate 2 you can simply double click the `.tmbundle` file to install it. Sublime Text requires you to copy the bundle content to some directory:

1. In Sublime Text, click on the `Preferences > Browse Packages…` menu.
2. Create a new directory and name it `VercorsPVL`.
3. Move the contents of `VercorsPVL.tmbundle` (that is, the `./Syntaxes` directory) into the directory you just created.
4. Restart Sublime Text.

[Visual Studio Code](https://code.visualstudio.com) (VS Code) also has support for TextMate bundles to do syntax highlighting (VS Code runs on Windows, Linux and OSX). Click [here](https://code.visualstudio.com/docs/extensions/themes-snippets-colorizers) for instructions on how to install this  (this has not been tested however).