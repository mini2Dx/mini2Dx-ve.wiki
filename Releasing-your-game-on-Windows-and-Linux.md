## Releasing on Windows

**Note:** You must be on Windows to package your game for Windows

Run the following command to generate an exe of your game.

```
gradlew.bat clean build bundleNative
```

The will create an folder under ```desktop/build/windows``` which will contain all the files you need to include to distribute your game. Your game can be launched using the .exe file in the folder.

## Releasing on Linux

**Note:** You must be on Linux to package your game for Linux

Run the following command to generate an executable of your game.

```
./gradlew clean build bundleNative
```

The will create an folder under ```desktop/build/linux``` which will contain all the files you need to include to distribute your game. Your game can be launched using the binary file in the folder.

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