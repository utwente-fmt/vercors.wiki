This document gives instructions on how to configure and use VerCors.

## Configuring VerCors for Eclipse
First make sure that Eclipse is installed. The installation instructions described below have been tested with Oxygen, release version 4.7.3a (April 2018). Also make sure that VerCors has been installed according to the instructions given on the [main Git page](https://github.com/utwente-fmt/vercors). Then do the following:

1. Install the Scala IDE plugin for Eclipse. Download- and installation instructions can be found [here](http://scala-ide.org/download/current.html). After providing the installation/update site in Eclipse, make sure that _all_ the suggested options are selected for installation.
2. Perform a command-line build of VerCors: open a terminal, change the directory to the root directory of VerCors and do `ant clean`, followed by `ant`. Please check for build errors afterwards; the build was probably unsuccessful if you see any errors, even though Ant may still give the verdict "_build successful_".
3. In Eclipse, create a new Java project (_File > New > Java Project_) with project name "HRE", and instead of using the default location, click "_Browse..._" and select the "./hre" subdirectory of your VerCors build.
4. Create another new Java project with project name "Viper API" and instead of using the default location, click "_Browse..._" and select the "./viper/viper-api" subdirectory of your VerCors build.
5. Create another Java project with project name "VCT parsers" and select the "./parsers" subdirectory of your VerCors build as its location.
6. Create another Java project with project name "VCT main" and select the "./vercors" subdirectory of your VerCors build.
7. Add the projects "HRE", "Viper API" and "VCT parsers" as dependencies to the "VCT main" project. To do this, go to the properties of the "VCT main" project, then to "_Java Build Path_" and then add the three projects under the "_Projects_" tab.

After performing these steps, Eclipse should _not_ give you any errors on any of the four new projects you just created. We will now continue to configure the Viper modules in Eclipse:

8. In Eclipse, create a new Scala project (_File > New > Project... > Scala Wizards > Scala Project_) with project name "Silver", and instead of using the default location, click "_Browse..._" and select the "./viper/silver" subdirectory of your VerCors build. Eclipse will probably provide some errors at this point. Further configuration of this new project is needed to fix these, which we shall do later.
9. Create a new Scala project with project name "Silicon" and choose the "./viper/silicon" subdirectory of your VerCors build as its location. Further configuration of this new project is needed, which we shall do later.
10. Create a new Scala project with project name "Carbon" and choose the "./viper/carbon" subdirectory of your VerCors build as its location. Further configuration of this new project is done later.
11. If Eclipse gives you errors saying "_Unable to find a Scala library_", then the Scala version configured in Eclipse is probably higher than the one used to build VerCors with. Do the following to solve this. Go to the properties of the Silver project, click on "_Scala Compiler_" in the menu and select version 2.11 in the "_Scala installation_" field. Then "_Apply and Close_". Repeat these steps for the Silicon and Carbon projects.
12. We will now fix the setup for the "Silver" project. Right-click on the Silver project, then navigate to "_Build Path > Configure Build Path.._". Change the "_Source folders on build path_" so that _only_ "Silver/src/main/scala" is listed. The "_Default output folder_" should be set to "Silver/target/scala-2.11/classes". Under the "_Projects_" tab, add the "Viper API" project as dependency. Under the "_Libraries_" tab, add "Silicon/target/scala-2.11/silicon.jar" as a dependency. After this, Eclipse should not give any more errors regarding the Silver project.

If you experience any problems getting VerCors to work with Eclipse while following these steps, do not hesitate to contact the developers for further help.