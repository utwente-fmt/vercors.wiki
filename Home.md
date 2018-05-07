This document gives instructions on how to configure and use VerCors.

## Configuring VerCors for Eclipse
First make sure that VerCors has been installed according to the instructions given on the main Git page, and that (the latest version of) Eclipse has been installed. Then do the following:

1. Install the Scala IDE plugin for Eclipse. Download- and installation instructions can be found [here](http://scala-ide.org/download/current.html). After providing the installation/update site in Eclipse, make sure that _all_ the suggested options are selected for installation.
2. Perform a command-line build of VerCors: open a terminal, change the directory to the root directory of VerCors and do `ant clean`, followed by `ant`. Please check for build errors afterwards; the build was probably unsuccessful if you see any errors, even though Ant may still give the verdict "_build successful_".
3. In Eclipse, create a new Java project (_File > New > Java Project_) with project name "HRE", and instead of using the default location, click "_Browse..._" and select the "./hre" subdirectory of your VerCors build.
4. In Eclipse, create a new Java project with project name "Viper API", and instead of using the default location, click "_Browse..._" and select the "./viper/viper-api" subdirectory of your VerCors build.
4. In Eclipse, create a new Java project with project name "VCT main", and instead of using the default location, click "_Browse..._" and select the "./vercors" subdirectory of your VerCors build.