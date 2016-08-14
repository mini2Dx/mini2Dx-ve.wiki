mini2Dx provides classes to simplify storing player data, preferences, etc. without having to worry about platform-dependent issues such as where data should be stored, file formats, etc. All data is represented in your code as normal Java objects and can be stored in JSON or XML format.

All player data functions are accessed through the [Mdx.playerData](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/playerdata/PlayerData.html) static variable.

In the following example, we'll save how many levels the player has completed. First, make a Java object to represent your data.

```java
public class PlayerData {
    @Field
    private int levelsComplete;

    public int getLevelsComplete() {
        return levelsComplete;
    }

    public void setLevelsComplete(int levelsComplete) {
        this.levelsComplete = levelsComplete;
    }
}
```

The [@Field annotation](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/serialization/annotation/Field.html) provides a marker for mini2Dx to know which fields to serialise. Next, we'll save the data to the player data directory as a JSON file.

```java
try {
   PlayerData data = new PlayerData();
   data.setLevelsComplete(20);
   Mdx.playerData.writeJson(data, "playerdata.json");
} catch (PlayerDataException e) {
   //Could not save the data, do something...
   e.printStackTrace();
}
```

It is then possible to load the data from the file later.

```java
try {
   PlayerData data = Mdx.playerData.readJson(PlayerData.class, "playerdata.json");
} catch (PlayerDataException e) {
   //Could not load the data, do something...
   e.printStackTrace();
}
```

The specific storage locations per platform are as follows:

| Platform      | Location      |
| ------------- | ------------- |
| Windows      | C:\Users\_user_\AppData\Roaming\\_yourGameIdentifier_ |
| Mac OS X      | ~/Library/Application\ Support/_yourGameIdentifier_  |
| Linux | ~/._yourGameIdentifier_  |
| iOS | App Data Storage   |
| Android | App Data Storage  |