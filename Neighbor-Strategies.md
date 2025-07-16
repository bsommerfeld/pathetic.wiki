A **Neighbor Strategy** defines the pathfinder's fundamental "move set." It provides a list of vectors that the algorithm uses to check for adjacent, reachable nodes from its current position. By changing the strategy, you control how an entity can move through your 3D world.

---
### Built-in Strategies

Pathetic provides common strategies in the `NeighborStrategies` class.

#### `VERTICAL_AND_HORIZONTAL`
This strategy only allows movement along the primary axes (6 directions). It's also known as Manhattan or cardinal movement.
* **Best for**: Strict grid-based worlds where diagonal movement is forbidden.

#### `DIAGONAL_3D`
This strategy allows movement to any of the 26 surrounding nodes in a 3x3x3 cube.
* **Best for**: Entities that can move freely in any direction, including all diagonals.

---
### Creating a Custom Strategy

Since `INeighborStrategy` is a `@FunctionalInterface`, you can easily define a custom move set with a lambda expression. The magnitude (or length) of the vectors you provide controls the "step size" of the pathfinder, which affects path density. Using values greater than `1.0` creates a low-density path by taking larger leaps, which is faster for long distances but may miss narrow passages. Conversely, using values less than `1.0` creates a high-density, high-precision path suitable for sub-grid movement, but at a higher performance cost.

#### Example

This strategy is for a ground-based robot that can move diagonally on a flat plane (X and Z axes) but cannot change its elevation (Y-axis).

```java
    // A custom strategy for 2D diagonal movement on a flat plane.
    INeighborStrategy flatDiagonalStrategy = () -> List.of(
        new PathVector(1, 0, 0), new PathVector(-1, 0, 0),
        new PathVector(0, 0, 1), new PathVector(0, 0, -1),
        new PathVector(1, 0, 1), new PathVector(-1, 0, -1),
        new PathVector(1, 0, -1), new PathVector(-1, 0, 1)
    );
```
---
### Configuring the Strategy

You apply your chosen strategy in the `PathfinderConfiguration`:

```java
    // Select a built-in strategy.
    PathfinderConfiguration config = PathfinderConfiguration.builder()
        .neighborStrategy(NeighborStrategies.DIAGONAL_3D)
        .build();

    // Or use your custom strategy.
    PathfinderConfiguration customConfig = PathfinderConfiguration.builder()
        .neighborStrategy(flatDiagonalStrategy)
        .build();
```

* **Next Step: [Pathfinder Initializer](Pathfinder-Initializer)**