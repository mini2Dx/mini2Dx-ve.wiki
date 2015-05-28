We recommend using the [parcl plugin](https://github.com/tomcashman/parcl) for releasing your games. It can bundle your game as native launchers for Windows, Mac and Linux.

First add the following to the top of your build.gradle:

```gradle
buildscript {
    repositories {
        mavenLocal()
        maven { url "http://maven.mini2dx.org/content/repositories/thirdparty" }
        maven { url "http://maven.mini2dx.org/content/repositories/releases" }
        mavenCentral()
    }
    dependencies {
        classpath group: 'com.battlebardgames.parcl', name: 'parcl', version: '1.0.2'
    }
}
```

Next, add the following to your desktop project. Make sure to set the path for your JRE correctly. Each platform is optional so it is possible to remove the exe (Windows), app (Mac OS X) and linux sections.

The list of OS X application categories can be found [here](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8).

```gradle
project(":game-desktop") {
    apply plugin: "application"
    apply plugin: "com.battlebardgames.parcl"

....

    parcl {
        exe {
            vmArgs = ["-Xmx1g"]
            exeName = "yourgamename"

            withJre("C:\\Program Files (x86)\\Java\\jdk1.7.0_75\\jre")
        }

        app {
            vmArgs = ["-Xmx1g"]
            appName = "Your Game Name"
            icon = "yourgameicon.icns"
            applicationCategory = "yourapplicationcategory"
            displayName = 'Your Game Name'
            identifier = 'yourgameidentifier'
            copyright = 'Copyright 2015 Your Name.'

            withJre("/Library/Java/JavaVirtualMachines/jdk1.7.0_75.jdk/Contents/Home")
        }

        linux {
            vmArgs = ["-Xmx1g"]
            binName = "yourgamename"

            withJre("/usr/lib/jvm/java-7-oracle/")
        }
    }
```

Finally, you can create your native launcher by running the following command.

```bash
gradle clean build bundleNative
```

**Note: This will only generate the native launcher for the current platform. You will need to run this on Windows to generate the Windows exe, on Mac OS X to generate the Mac OS X app, etc.**