This document gives instructions on how to configure and use VerCors.

## Configuring VerCors for Eclipse
1. Install the Scala IDE plugin for Eclipse. Download- and installation instructions can be found [here](http://scala-ide.org/download/current.html). Make sure that you select _all_ the installable options suggested by the update site.
2. Perform a command-line build of VerCors: open a terminal, change the directory to the root directory of VerCors and type `ant clean`, followed by `ant`. Please check for build errors; if you see any errors, then the build was probably unsuccessful, even though Ant may still give the verdict "_build successful_".