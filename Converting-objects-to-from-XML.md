mini2Dx provides a simple way to convert your Java objects to/from [XML](http://en.wikipedia.org/wiki/XML). This is useful if you're storing configuration, storing player data, etc.

To use this feature, access it through the [Mdx.xml](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/serialization/XmlSerializer.html) static variable.

The following example converts an object to XML and prints it out to System.out. First, make a Java object to represent your data.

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

The [@Field annotation](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/serialization/annotation/Field.html) provides a marker for mini2Dx to know which fields to serialise. Next, convert it to a XML string.

```java
PlayerData data = new PlayerData();
data.setLevelsComplete(20);
String xml = Mdx.xml.toXml(data);
System.out.println(xml);
```

It is then possible to convert the XML back to a Java object.

```java
PlayerData data = Mdx.xml.fromXml(xml, PlayerData.class);
```