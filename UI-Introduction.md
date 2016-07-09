The common method for adding UI to your mini2Dx game is to use the mini2Dx-ui framework, however LibGDX's [Scene2D](https://github.com/libgdx/libgdx/wiki/Scene2d) is also supported by the Graphics class.

## Set Up

**Requires mini2Dx 1.3.0 or above**

First add the mini2Dx-ui dependency to your core project.

```gradle
project(":core") {
        ...
        dependencies {
                ...
                compile "org.mini2Dx:mini2Dx-ui:$mini2DxVersion"
                ...
        }
}
```

## Introduction

The principle behind mini2Dx-ui is to write your UI once and be capable of it working on every device with any input source and little code change. To achieve this, the UI framework uses a [responsive design pattern](https://en.wikipedia.org/wiki/Responsive_web_design) (though non-responsive UI is also supported). This is explained below.

## Grid System

The UI uses a grid system that splits the game window into 12 columns - similar to [Bootstrap's Grid System](http://getbootstrap.com/css/#grid). The UI then categories the current game window width as a ScreenSize.

These [ScreenSize]() values are defined as follows:

* XS - Extra small: 0px - 765px
* SM - Small: 768px - 991px
* MD - Medium: 992px - 1199px 
* LG - Large: 1200px - 1599px
* XL - Extra Large: 1600px+

Any UiElement that has a ```setLayout()``` method can be set to a column size or a pixel size. You can then specify different sizes based on the screen size. In the following example, the Column instance would take up the width of 4 columns on an XS screen, 3 columns on an MD screen and then 1 column on an XL screen.

```java
Column column = new Column();
...
column.setLayout("xs-4c md-3x xl-1c");
```

For setting pixel sizes, simply replace the ```c``` with ```px```.

```java
column.setLayout("xs-400px md-300px xl-100px");
```

However, the following must be noted:

* If no size rule is applied to the element, the default is ```xs-12c```
* If no size rule for the current ScreenSize exists, the element will use the closest smaller screen size.

## Creating a UiContainer

Before you can create UI elements, you need a UiContainer to add them to. The UiContainer is responsible for laying out the UI and sending input through the element tree. The UiContainer requires an AssetManager for loading required themes and resources. If you want to use the default theme provided by mini2Dx-ui, you'll need to provide a FallbackFileHandleResolver to the AssetManager.

First let's set up a basic game that initialises and runs a UiContainer.

```java
public class UiContainerExample extends BasicGame {
    private AssetManager assetManager;
    private UiContainer uiContainer;

    @Override
    public void initialise() {
        //Create fallback file resolver so we can use the default mini2Dx-ui theme
        FileHandleResolver fileHandleResolver = new FallbackFileHandleResolver(new ClasspathFileHandleResolver(), new InternalFileHandleResolver());

        //Create asset manager for loading resources
        assetManager = new AssetManager(fileHandleResolver);

        //Add mini2Dx-ui theme loader
        assetManager.setLoader(UiTheme.class, new UiThemeLoader(fileHandleResolver));

        //Load default theme
        assetManager.load(UiTheme.DEFAULT_THEME_FILENAME, UiTheme.class);

        uiContainer = new UiContainer(this, assetManager);
    }

    @Override
    public void update(float delta) {
        if(!assetManager.update()) {
                //Wait for asset manager to finish loading assets
                return;
        }
        if(!uiContainer.isThemeApplied()) {
                uiContainer.setTheme(assetManager.get(UiTheme.DEFAULT_THEME_FILENAME, UiTheme.class));
        }
        uiContainer.update(delta);
    }

    @Override
    public void interpolate(float alpha) {
        uiContainer.interpolate(alpha);
    }

    @Override
    public void render(Graphics g) {
        uiContainer.render(g);
    }
}
```

## UI elements

The following UI elements are currently supported by the framework:

* ContentButton
* Image
* ImageButton
* Label
* ScrollBox
* Select
* TabView
* Tab
* TextBox
* TextButton

On top of these elements, there are layout elements for structuring the UI.

* Column (can be set to width of multiple columns)
* Row

Finally, to add your elements to the container, you must use one of the following:

* AbsoluteContainer
* AbsoluteModal
* AlignedModal

The difference between a Modal and a Container is that a Modal can have navigation and hotkeys attached to it.

To simplify creating your UIs, all elements can be loaded and saved using ```Mdx.xml```. The following example shows a 

## Sending input to the UiContainer

The UiContainer implements the [InputProcessor](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/InputProcessor.html) interface from LibGDX. This means if you want the UiContainer to receive input you can either set it as the main InputProcessor or add it to an [InputMultiplexer](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/InputMultiplexer.html). The UiContainer will return true on methods (blocking subsequent processors receiving input) if a UI element handles the input.

```java
Gdx.input.setInputProcessor(uiContainer);

//or

InputMultiplexer inputMultiplexer = new InputMultiplexer();
...
inputMultiplexer.add(0, uiContainer);
```
