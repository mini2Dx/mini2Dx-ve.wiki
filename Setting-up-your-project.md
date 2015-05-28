## Prerequisites

* [Java Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)

**Note:** mini2Dx will be sticking with Java 7 until Android fully supports Java 8.

## mini2Dx Project Generator

mini2Dx uses [Gradle](http://gradle.org/) as its build system. However, setting up a gradle project from scratch can be tricky. So mini2Dx uses a modified version of the LibGDX project generator to generate a basic project template for you.

First, download the project generator for your platform.
* [mini2Dx Project Generator - Windows](http://downloads.mini2dx.org/mini2Dx-project-generator-windows.zip)
* [mini2Dx Project Generator - Mac OS X](http://downloads.mini2dx.org/mini2Dx-project-generator-mac.zip)
* [mini2Dx Project Generator - Linux](http://downloads.mini2dx.org/mini2Dx-project-generator-linux.zip)

Unzip the tool and run the app. The following window will appear.

![mini2Dx Project Generator](https://raw.githubusercontent.com/wiki/mini2Dx/mini2Dx/images/project-generator.png)

**Warning: If you want to add platforms later, you'll have to do it manually**

Fill out the form and click 'Generate' to generate your project. You are now ready to import the project into your IDE.
* Importing into Eclipse
* Importing into IntelliJ
* Importing into NetBeans
* Using the command line

## Project Layout

The project layout is the same as a LibGDX project.

```
settings.gradle            <- modules definitions
build.gradle               <- main Gradle build file, defines dependencies and plugins
gradlew                    <- script that will run Gradle on Unix systems
gradlew.bat                <- script that will run Gradle on Windows
gradle                     <- local gradle wrapper
local.properties           <- Intellij only file, defines android sdk location

core/
    build.gradle           <- Gradle build file for core project
    src/                   <- Source folder for all your game's code

desktop/
    build.gradle           <- Gradle build file for desktop project
    src/                   <- Source folder for your desktop project, contains Desktop launcher class

android/
    build.gradle           <- Gradle build file for android project
    AndroidManifest.xml    <- Android specific config
    assets/                <- contains for your graphics, audio, etc.  Shared with other projects.
    res/                   <- contains icons for your app and other resources
    src/                   <- Source folder for your Android project, contains Android launcher class

ios/
    build.gradle           <- Gradle build file for the ios project
    src/                   <- Source folder for your iOS project, contains iOS launcher class
```