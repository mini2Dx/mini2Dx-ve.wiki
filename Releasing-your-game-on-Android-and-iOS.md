## Releasing your game on Android

To create an APK of your game, run the following command.

```
./gradlew assembleRelease
```

or on Windows:
```
./gradlew.bat assembleRelease
```

This will create an unsigned APK in release mode in the ```android/build/outputs/apk``` folder. Next you will need to [sign the APK](http://developer.android.com/tools/publishing/app-signing.html) so that it can be installed on Android devices. If you do not sign it, you will only be able to install it on devices that allow [installation from unknown sources](http://developer.android.com/distribute/open.html#unknown-sources).

## Releasing your game on iOS

To create an IPA of your game, run the following command.

```
./gradlew createIPA
```

This will create an IPA in the ```ios/build/robovm``` folder. You can then follow Apple's guide on [app store distribution](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/Introduction/Introduction.html).