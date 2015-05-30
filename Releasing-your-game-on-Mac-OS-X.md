## Releasing on Mac OS X

**Note:** You must be on Mac OS X to package your game for Mac OS X

First, it is recommended to include a Java Runtime Environment in your packaged Mac app to simplify installation for players. This is also required if you want to distribute your game on the Mac app store. To do this, add the withJre option the app section of your build.gradle file, for example:

```gradle
//...
        app {
            //...

            withJre("/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home")
        }
//...
```

Run the following command to generate an executable of your game.

```
gradlew clean build bundleNative
```

The will create an folder under ```desktop/build/mac``` which will a .app of your game.

## Signing your game

Since Mac OS X Mountain Lion, Apple has required applications to be signed by developers.

**For distribution outside of the Mac App Store**

To distribute your game outside of the Mac App Store, you need to [create a Developer ID with Apple](https://developer.apple.com/library/mac/documentation/IDEs/Conceptual/AppDistributionGuide/DistributingApplicationsOutside/DistributingApplicationsOutside.html). Once you have downloaded and installed your Developer ID certificate, you can easily find it using the following command:

```sh
certtool y | grep Developer\ ID
```

Once you have found the certificate name, e.g. ```Developer ID Application: Your Name (XXXXXXXXXX)```, you can use the codesign tool to sign your app and verify the signing against the Gatekeeper application. Here's an example set of commands for doing this.

```sh
gradlew clean build bundleNative
cd desktop/build/mac

//Note: The following command is only needed if you included a JRE
codesign -s "Developer ID Application: Your Name (XXXXXXXXXX)" --deep Your\ Game\ Name.app/Contents/PlugIns/jdk1.7.0_75.jdk

codesign -s "Developer ID Application: Your Name (XXXXXXXXXX)" --deep Your\ Game\ Name.app/
codesign -d --verbose=4 Your\ Game\ Name.app/
spctl --assess --verbose=4 --type execute Your\ Game\ Name.app/
```

**For distribution on the Mac App Store**

```TODO```

## Configuring your packaged game

Your build.gradle file will have some configuration similar to the following under the desktop project dependencies which you can modify to configure how much memory your game requires, the name of the game, copyright, etc.

```gradle
    parcl {
        exe {
            vmArgs = ["-Xmx1g"]
            exeName = "my mini2Dx game"
        }
        app {
            vmArgs = ["-Xmx1g"]
            appName = "my mini2Dx game"
            icon = "icon.icns"
            applicationCategory = "public.app-category.adventure-games"
            displayName = "my mini2Dx game"
            identifier = "com.example.mymini2Dxgame"
            copyright = "Copyright 2015 Your Company Name"
        }
        linux {
            vmArgs = ["-Xmx1g"]
            binName = "my-mini2Dx-game"
        }
    }
```