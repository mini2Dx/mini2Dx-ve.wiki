mini2Dx is built on top of libgdx so we'll need to use some of their resources to get set up.

## Step 1: Set up your development environment

Please see the development environment set up guide on the libgdx wiki.

[Libgdx - Setting up your Development Environment](https://github.com/libgdx/libgdx/wiki/Setting-up-your-Development-Environment-%28Eclipse%2C-Intellij-IDEA%2C-NetBeans%29)

## Step 2: Create a libgdx project

Follow the libgdx project set up guide but DO NOT select HTML as a build option. mini2Dx currently does not support HTML builds.

[Libgdx - Create a libgdx project](https://github.com/libgdx/libgdx/wiki/Project-Setup-Gradle)

## Step 3: Updated your build.gradle file for mini2Dx

First add a variable to the ext section to store the mini2Dx version.

```gradle
...
ext {
        appName = 'my-gdx-game'
        mini2DxVersion = '0.10.0'
...
```

Next add the mini2Dx repositories to the repositories section under 'allprojects'.

```gradle
repositories {
   mavenLocal()
   maven { url "http://maven.mini2dx.org/content/repositories/thirdparty" }
   maven { url "http://maven.mini2dx.org/content/repositories/releases" }
   maven { url "https://oss.sonatype.org/content/repositories/snapshots/" }
   maven { url "https://oss.sonatype.org/content/repositories/releases/" }
   mavenCentral()
}
```

Next, replace the libgdx dependencies in the core and desktop projects with the appropriate mini2Dx dependency.

```gradle
project(":core") {
    apply plugin: "java"

    dependencies {
        compile "org.mini2Dx:mini2Dx-core:$mini2DxVersion"
    }
}
```

```gradle
project(":desktop") {
    apply plugin: "java"

    dependencies {
        compile project(":core")
        compile "org.mini2Dx:mini2Dx-desktop:$mini2DxVersion"
    }
}
```

If you have a Android or iOS project, add the mini2Dx dependency to the existing list of dependencies

```gradle
...
compile "org.mini2Dx:mini2Dx-android:$mini2DxVersion"
...
```

```gradle
...
compile "org.mini2Dx:mini2Dx-ios:$mini2DxVersion"
...
```

## Step 4: Import your project into your development environment

Follow the libgdx guide to import the project into the development environment you set up in Step 1.

* [Eclipse](https://github.com/libgdx/libgdx/wiki/Gradle-and-Eclipse)
* [Intellij IDEA](https://github.com/libgdx/libgdx/wiki/Gradle-and-Intellij-IDEA)
* [NetBeans](https://github.com/libgdx/libgdx/wiki/Gradle-and-NetBeans)
* [Command Line](https://github.com/libgdx/libgdx/wiki/Gradle-on-the-Commandline)