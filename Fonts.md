Mini2Dx has support for TrueTypeFonts through the freetype LibGDX extension.

**Note:** Due to mini2Dx placing its origin in the top left corner of the screen (LibGDX places its origin on the bottom left), all fonts have to be flipped when loaded.

**Loading a font**
```java
//Generate a font object for font.ttf at size 40px
FreeTypeFontGenerator generator = new FreeTypeFontGenerator(Gdx.files.internal("font.ttf"));
BitmapFont font = generator.generateFont(40, FreeTypeFontGenerator.DEFAULT_CHARS, true);
```

**Setting a font as the Graphics context font**
```java
	public void render(Graphics g) {
		//Set the graphics font
		g.setFont(font);
		//Draw using the font
		g.drawString("Hello, world!", 32, 32);
	}
```

**Allowing the font to scale smoothly**
```java
font.setUseIntegerPositions(false);
font.getRegion().getTexture().setFilter(TextureFilter.Linear, TextureFilter.Linear);
```