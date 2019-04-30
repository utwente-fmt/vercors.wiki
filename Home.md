## Currently broken
The description below to configure VerCors for eclipse is currently broken, but is currently being fixed. ~Pieter

This document gives instructions on how to configure a development environment for VerCors.

## TODO home Readme.md:
 - JDK 8 should not be required, now installed openjdk11 & works
 - should not need to get apache commons
 - why do we distribute vct-sbt if it is required anyway
 - ant comes with eclipse on linux

## Configuring VerCors for Eclipse
First make sure that Eclipse is installed. The installation instructions described below have been tested with Ubuntu 18.04 and Eclipse version 4.11.0 (March 2019) from snap, not apt. The version from the eclipse website should be equivalent. Also make sure that VerCors has been installed according to the instructions given on the [main Git page](https://github.com/utwente-fmt/vercors).

Install the Scala IDE plugin for Eclipse. Download- and installation instructions can be found [here](http://scala-ide.org/download/current.html). After providing the installation/update site in Eclipse, make sure that _all_ the suggested options are selected for installation. After installation has completed, navigate to Help > Install new software > Manage, and go to Scala > Compiler. We have to give scalac more memory to compile VerCors than is available by default, so enter "-J-Xmx2048m" under "Additional command line options" to increase the limit to 2048MB.

Install the eclipse plugin for sbt, instructions for which can be found [here](https://github.com/sbt/sbteclipse). It is recommended that you install it in the global file, and not in the vercors file.

### Configuring the VerCors modules
1. Navigate to the vercors subdirectory using a terminal, and run `sbt eclipse`. This will generate all the eclipse projects necessary to build vercors within eclipse.
2. In eclipse, go to File > Import and select General > Existing Projects into Workspace. Select the vercors subdirectory, and tick Search for nested projects. If all went well, it should list all the vercors subprojects (vercors, hre, parsers, viper, silicon, etc.). Click finish.

**current problem: sbt eclipse for some reason does not generate silicon, but does generate silicon/common?**

3. Eclipse will automatically build vercors; wait for it to finish.
2. Perform a command-line build of VerCors: open a terminal, change the directory to the root directory of VerCors and do `ant clean`, followed by `ant`. Please check for build errors afterwards; the build was probably unsuccessful if you see any errors, even though Ant may still give the verdict "_build successful_".
3. In Eclipse, create a new Java project (_File > New > Java Project_) with project name "HRE", and instead of using the default location, click "_Browse..._" and select the `./hre` subdirectory of your VerCors build.
4. Create another new Java project with project name "Viper API" and instead of using the default location, click "_Browse..._" and select the `./viper/viper-api` subdirectory of your VerCors build.
5. Create another Java project with project name "VCT parsers" and select the `./parsers` subdirectory of your VerCors build as its location.
6. Create another Java project with project name "VCT main" and select the `./vercors` subdirectory of your VerCors build. After creating the project, add a Scala-nature to the project: "_Right-click on VCT main > Configure > Add Scala Nature_". If Eclipse complains about incompatible Scala versions, try to change the version of the Scala nature and see if that resolves the incompatibility errors. After doing this, add the projects "HRE", "Viper API" and "VCT parsers" as dependencies to the "VCT main" project. To do this, go to the properties of the "VCT main" project, then to "_Java Build Path_" and then add the three projects under the "_Projects_" tab. Finally, go to the "_Java Build Path_" properties of the VCT Main project (via "_Right-click on project > Build Path > Configure Build Path_"), navigate to the "_Source_" tab, and make sure that there are only two sources listed, which are `VCT main/src/main/java` and `VCT main/target/scala-2.11/src_managed/main/antlr4`; remove all other sources.

Now try to rebuild VerCors from the console using `ant clean` and `ant`. After performing these steps, Eclipse should _not_ give you any errors on any of the four new projects you just created. If there are any, try to resolve those first before continuing. We will now continue to configure the Viper modules in Eclipse.

### Configuring the Viper modules
1. In Eclipse, create a new Scala project (_File > New > Project... > Scala Wizards > Scala Project_) with project name "Silver", and instead of using the default location, click "_Browse..._" and select the `./viper/silver` subdirectory of your VerCors build. Eclipse will probably provide some errors at this point. Further configuration of this new project is needed to fix these, which we shall do later.
2. Create a new Scala project with project name "Silicon" and choose the `./viper/silicon` subdirectory of your VerCors build as its location. Further configuration of this new project is needed, which we shall do later.
3. Create a new Scala project with project name "Carbon" and choose the `./viper/carbon` subdirectory of your VerCors build as its location. Further configuration of this new project is done later.
4. If Eclipse gives you errors saying "_Unable to find a Scala library_", then the Scala version configured in Eclipse is probably higher than the one used to build VerCors with. Do the following to solve this. Go to the properties of the Silver project, click on "_Scala Compiler_" in the menu and select version 2.11 in the "_Scala installation_" field. Then "_Apply and Close_". Repeat these steps for the Silicon and Carbon projects.
5. We will now fix the setup for the "Silver" project. Right-click on the Silver project, then navigate to "_Build Path > Configure Build Path.._". Change the "_Source folders on build path_" entries so that _only_ `Silver/src/main/scala` is listed. The "_Default output folder_" should be set to `Silver/target/scala-2.11/classes`. Under the "_Projects_" tab, add the "Viper API" project as dependency. Under the "_Libraries_" tab, add `Silicon/target/scala-2.11/silicon.jar` as a dependency. After this, Eclipse should not give any more errors on the Silver project.
6. We will now fix the setup for the "Silicon" project. Again navigate to the "_Java Build Path_" window. Change the "_Source folders on build path_" entries so that _only_ `Silicon/src/main/scala` is listed. The "_Default output folder_" should be set to `Silicon/target/scala-2.11/classes`. Under the "_Projects_" tab, add the "Viper API" project as dependency. Under the "_Libraries_" tab, add `Silicon/target/scala-2.11/silicon.jar` as a dependency. After this, Eclipse should not give any more errors on the Silicon project.
7. We will now fix the setup for the "Carbon" project. Navigate to the "_Java Build Path_" window. Change the "_Source folders on build path_" entries so that _only_ `Carbon/src/main/scala` is listed. The "_Default output folder_" should be set to `Carbon/target/scala-2.11/classes`. Under the "_Projects_" tab, add the "Viper API" project as dependency. Under the "_Libraries_" tab, add `Carbon/target/scala-2.11/carbon.jar` as a dependency. After this, Eclipse should not give any more errors on the Carbon project.

After configuring the VerCors and Viper modules you should have seven new Eclipse projects without any errors. If you experience any problems getting VerCors to work with Eclipse while following these steps, do not hesitate to contact the developers for further help.

### Running VerCors from Eclipse
To run VerCors from Eclipse, and thereby allow debugging within Eclipse, a _Run Configuration_ needs to be created and used. To create a run configuration, do the following. In the menu, navigate to "_Run > Run Configurations..._". Select "_Java Application_" in the left menu and press the "New" button/icon in the toolbar. From here you can assign a name to the new configuration, for example "VerCors". Under "_Project_" select the "VCT main" project. Under "_Main class_" select or type `vct.main.Main`. Under the "_Arguments_" tab, type `${string_prompt}` in the "_Program arguments_" field, so that every time VerCors is run with this new configuration, a pop-up window will be given in which arguments to VerCors can be specified. Moreover, in the "_VM arguments_" field, type `-Xss16m`, which increases the stack size to 16MB for VerCors runs (the default stack size may not be enough). Finally, move to the "_Environment_" tab, click on the button "_New..._", and add a new environment variable with name `VCT_HOME` and as value the path to the root directory of your VerCors installation.

After performing these steps, you should be able to run VerCors from Eclipse via the "_Run_" option (do not forget selecting the new run configuration). The output of VerCors is then printed in Eclipse console view.