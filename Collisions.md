mini2Dx provides several classes for storing collision data depending on how you want to handle collisions.

## Quads

The [Quad](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/collisions/Quad.html) and [CollisionPoint](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/engine/geom/CollisionPoint.html) classes are useful if all your objects are moving freely and their collision area is represented by a point coordinate.

```java
Quad<CollisionPoint> collisions = new Quad<CollisionPoint>();
//Add a collision
collisions.add(new CollisionPoint(4f, 4f));
//Get all collisions in an area
List<CollisionPoint> collisionsInArea = new ArrayList<CollisionPoint>();
collisions.getElementsWithinRegion(collisionsInArea, new Rectangle(0f, 0f, 2f, 2f));
//collisionsInArea now has a list of collisions in the rectangle's area
```

## RegionQuads

The [RegionQuad](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/collisions/RegionQuad.html) and [CollisionBox](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/engine/geom/CollisionBox.html) classes are useful if all your objects are moving freely and their collision area is represented by a rectangle.

```java
RegionQuad<CollisionBox> collisions = new RegionQuad<CollisionBox>();
//Add a collision
collisions.add(new CollisionBox(4f, 4f, 2f, 2f));
//Get all collisions in an area
List<CollisionBox> collisionsInArea = new ArrayList<CollisionBox>();
collisions.getElementsWithinRegion(collisionsInArea, new Rectangle(0f, 0f, 2f, 2f));
//collisionsInArea now has a list of collisions intersecting or within the rectangle's area
```