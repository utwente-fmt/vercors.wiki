This document gives instructions on how to configure and use VerCors.

## Configuring VerCors for Eclipse
1. Install the Scala IDE plugin for Eclipse. Download- and installation instructions can be found [here](http://scala-ide.org/download/current.html). After providing the installation/update site in Eclipse, make sure that _all_ the suggested options are selected for installation.
2. Perform a command-line build of VerCors: open a terminal, change the directory to the root directory of VerCors and type `ant clean`, followed by `ant`. Please check for build errors afterwards; the build was probably unsuccessful if you see any errors, even though Ant may still give the verdict "_build successful_".