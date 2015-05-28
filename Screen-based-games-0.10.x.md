It is easier to split the various parts of a game into multiple game screen, e.g. LoadingScreen, MainMenuScreen, InGameScreen, etc.

Mini2Dx provides the ScreenBasedGame class to allow for implementation of this. In the example below the developer has implemented a game with two screens; A loading screen and an in-game screen. The game will start on the loading screen and fade to the in-game screen after 4 seconds.

```java
public class ExampleGame extends ScreenBasedGame {
	@Override
	public void initialise() {
		this.addScreen(new LoadingScreen());
		this.addScreen(new InGameScreen());
	}

	@Override
	public int getInitialScreenId() {
		return LoadingScreen.ID;
	}
}
```

```java
public class LoadingScreen implements GameScreen {
	public static int ID = 1;

	private float loadingTime = 4f;

	public void initialise(GameContainer gc) {}

	public void update(GameContainer gc, ScreenManager screenManager, float delta) {
		if(loadingTime > 0f) {
			loadingTime -= delta;
			if(loadingTime < 0f) {
				//Fade to InGameScreen after 4 seconds
				screenManager.enterGameScreen(InGameScreen.ID, new FadeOutTransition(),
			new FadeInTransition());
			}
		}
	}

	public void interpolate(GameContainer gc, float alpha) {
	}

	public void render(GameContainer gc, Graphics g) {
		g.drawString("Loading...", 32, 32);
	}

	public void preTransitionIn(Transition transitionIn) {
		// Called before transitioning in
	}

	public void postTransitionIn(Transition transitionIn) {
		// Called after transitioning in
	}

	public void preTransitionOut(Transition transitionOut) {
		// Called before transitioning out
	}

	public void postTransitionOut(Transition transitionOut) {
		// Called after transitioning out
	}

	public int getId() {
		return ID;
	}
}
```

```java
public class InGameScreen implements GameScreen {
	public static int ID = 2;

	public void initialise(GameContainer gc) {
	}

	public void update(GameContainer gc, ScreenManager screenManager, float delta) {
	}

	public void interpolate(GameContainer gc, float alpha) {
	}

	public void render(GameContainer gc, Graphics g) {
		g.drawString("In-game!!!", 32, 32);
	}

	public void preTransitionIn(Transition transitionIn) {
		// Called before transitioning in
	}

	public void postTransitionIn(Transition transitionIn) {
		// Called after transitioning in
	}

	public void preTransitionOut(Transition transitionOut) {
		// Called before transitioning out
	}

	public void postTransitionOut(Transition transitionOut) {
		// Called after transitioning out
	}

	public int getId() {
		return ID;
	}
}
```