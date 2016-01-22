Once you have [generated your mini2Dx project](https://github.com/mini2Dx/mini2Dx/wiki/Setting-up-your-project) you're ready to import it into Eclipse.

## Setting up Eclipse

You need to install the following for mini2Dx development.

* [Java Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
* [Android SDK](http://developer.android.com/sdk/installing/index.html?pkg=tools) (If developing for Android)
* [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads/)
* [Eclipse Development Tools for Android](http://developer.android.com/tools/sdk/eclipse-adt.html)
* [Eclipse Gradle Tools](https://github.com/spring-projects/eclipse-integration-gradle/) (See Installing Gradle Tooling from update site)

If developing for iOS, you'll also need the following.

* Mac OS X (iOS Development is only possible on Mac)
* The latest XCode installed (available for free on the Mac App Store)
* [RoboVM for Eclipse](http://robovm.com/support/documentation/#robovm-for-eclipse)

## Importing your project

* Go to ```File -> Import -> Gradle -> Gradle Project```
* Click Browse and select your project's folder
* Click Build Model. After a while, you'll see a root project and subprojects for each platform your chose.
* Select all projects and click Finish.

## Common Problems

Your Eclipse workspace folder must not be the same as your project's root folder (see this [issue](https://github.com/libgdx/libgdx/issues/1537)).

If you run into problems with missing artifacts, you need to delete your .m2 folder in the appropriate location:
* Windows: C:\Users\username\.m2
* Mac OS X: /Users/username/.m2
* Linux: /home/username/.m2

If you encounter a ```Unsupported major.minor version``` error, you have an incorrect version of Java installed. Please ensure you have Java 7 installed.

## Running your project

**Desktop**

* Right-click the desktop project.
* Select ```Run as -> Java Application```
* Select the Desktop main class (DesktopLauncher).

**Android**

* Make sure you have a device connected and that it shows up in the DDMS (see [Android Developer Guide](http://developer.android.com/guide/index.html)).
* Right-click the android project.
* Select ```Run as -> Android Application```.

**iOS**

* Right-click the iOS project.
* To run on a connected device, select ```Run as -> iOS Device App```. Make sure you have [provisioned your device](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Introduction/Introduction.html) before you run it.
* To run on the iOS simulator, select ```Run as -> iOS Simulator App```.

## Releasing your project

It's best to release your project from the command line.

* [Windows and Linux](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Windows-and-Linux)
* [Mac OS X](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Mac-OS-X)
* [Android and iOS](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Android-and-iOS)