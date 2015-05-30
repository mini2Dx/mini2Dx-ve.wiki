mini2Dx provides a simple way to convert your Java objects to/from [JSON](http://en.wikipedia.org/wiki/JSON) strings. This is useful if you're storing configuration, storing player data, reading/writing data from/to a HTTP service, etc.

To use this feature, access it through the [Mdx.json](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/serialization/JsonSerializer.html) static variable.

The following example converts an object to JSON and prints it out to System.out. First, make a Java object to represent your data.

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

The [@Field annotation](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/serialization/annotation/Field.html) provides a marker for mini2Dx to know which fields to serialise. Next, convert it to a JSON string.

```java
PlayerData data = new PlayerData();
data.setLevelsComplete(20);
String json = Mdx.json.toJson(data);
System.out.println(json);
```

It is then possible to convert the JSON string back to a Java object.

```java
PlayerData data = Mdx.json.fromJson(json, PlayerData.class);
```