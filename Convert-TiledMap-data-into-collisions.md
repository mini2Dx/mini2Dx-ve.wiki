From 1.1.0 onwards, it is possible to convert TiledMap data into collision data.

## Basics

To get a basic 2D array of collisions, simply call the static mapCollisionsByLayer method in the [TiledCollisionMapper](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/tiled/collisions/TiledCollisionMapper.html) class. This useful if you're implementing a grid-based game and do not need to check collisions on a per pixel basis.

**Note: This is an expensive call, it is best to call this once and cache the result**

```java
byte[][] collisions = TiledCollisionMapper.mapCollisionsByLayer(tiledMap, "CollisionLayerName");
```

The 2D array returned contains the collisions in an X,Y coordinate system. The value will be equal to 1 if there is a collision. For example, to check if a collision is at tile X = 7 and Y = 10, do the following:

```java
byte[][] collisions = TiledCollisionMapper.mapCollisionsByLayer(tiledMap, "CollisionLayerName");
if(collisions[7][10] == 1) {
   //There is a collision at 7,10
}
```

## Using a QuadTree

For games that need to detect collisions on a pixel by pixel basis, a [QuadTree](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/core/collisions/RegionQuad.html) is typically used to store collisions. mini2Dx provides utilities to convert the TiledMap into collisions in a QuadTree.

First, decide how to represent your collision data. The easiest way to do this is to extend the [CollisionBox](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/core/engine/geom/CollisionBox.html) class.

```java
public class MyCollisionData extends CollisionBox {
    public MyCollisionData(float x, float y, float width, float height) {
        super(x, y, width, height);
    }
}
```

Next, implement the [TiledCollisionFactory](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/tiled/collisions/TiledCollisionFactory.html) interface.

```java
public class MyCollisionDataFactory implements TiledCollisionFactory<MyCollisionDataFactory> {

	@Override
	public MyCollisionDataFactory createCollision(Tile tile, float x, float y, float width, float height) {
		return new MyCollisionDataFactory(x, y, width, height);
	}

	@Override
	public MyCollisionDataFactory createCollision(TiledObject tiledObject) {
		return new MyCollisionDataFactory(tiledObject.getX(), tiledObject.getY(), tiledObject.getWidth(),
				tiledObject.getHeight());
	}

}
```

Finally, create a [TiledCollisionMapper](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/tiled/collisions/TiledCollisionMapper.html) instance that uses your TiledCollisionFactory and extract your data from a layer on the map.

```java
Quad<MyCollisionData> quadTree = new Quad<MyCollisionData>();
TiledCollisionMapper<MyCollisionData> collisionMapper = new TiledCollisionMapper<MyCollisionData>(new MyCollisionDataFactory());

collisionMapper.mapCollisionsByLayer(quadTree, tiledMap, "TileLayerName");

//quadTree now contains all collisions extracted from the "TileLayerName" layer of the TiledMap
```

## Optimisation

It is possible to merge collisions together to reduce the space and time complexity of searching through your QuadTree. This is commonly applied to static collisions that don't move.

```java
collisionMapper.mapAndMergeCollisionsByLayer(quadTree, tiledMap, "TileLayerName");
```

By default this will only merge tiles with the same tile ID (i.e. the same texture). To apply more complex merges, implement the [TiledCollisionMerger](http://mini2dx.org/javadoc/1.1.0/org/mini2Dx/tiled/collisions/TiledCollisionMerger.html) interface and pass it to the TiledCollisionMapper constructor.

```java
MyTiledCollisionMerger tiledCollisionMerger = new MyTiledCollisionMerger();
TiledCollisionMapper<MyCollisionData> collisionMapper = new TiledCollisionMapper<MyCollisionData>(new MyCollisionDataFactory(), tiledCollisionMerger);
```