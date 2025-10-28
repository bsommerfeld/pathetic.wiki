## PathfinderFactory and AStarPathfinderFactory

The `PathfinderFactory` is the entry point for creating a `Pathfinder` instance. It follows the factory design pattern, which decouples your code from the specific pathfinding algorithm being used.

This allows you to select an algorithm (like A*) and instantiate it without tying your code directly to that algorithm's implementation.

---

### The `PathfinderFactory` Interface

The `PathfinderFactory` is an interface that defines a standard contract for creating pathfinders. Any class that implements this interface will provide one or more methods to get a ready-to-use `Pathfinder` object.

Its primary methods are:
* **`createPathfinder()`**: Creates a pathfinder with a default, sensible configuration.
* **`createPathfinder(PathfinderConfiguration)`**: Creates a pathfinder with your own custom configuration, giving you full control over its behavior.
* **`createPathfinder(PathfinderConfiguration, PathfinderInitializer)`**: An advanced method that allows for post-creation setup using an initializer.

---

### `AStarPathfinderFactory`: The A* Implementation

The `AStarPathfinderFactory` is the concrete implementation used to create an **A\*** pathfinder. You'll use this class whenever you want to perform a search using the A* algorithm.

#### Usage Example

Here is how you use the factory to get a pathfinder instance:

```java
// 1. Instantiate the factory for the desired algorithm (A* in this case).
PathfinderFactory aStarFactory = new AStarPathfinderFactory();

// 2. Create a pathfinder with default settings.
Pathfinder defaultPathfinder = aStarFactory.createPathfinder();

// 3. Or, create a pathfinder with a custom configuration for advanced control.
PathfinderConfiguration customConfig = PathfinderConfiguration.builder()
        .maxLength(500)
        .neighborStrategy(NeighborStrategies.VERTICAL_AND_HORIZONTAL)
        .build();

Pathfinder customPathfinder = aStarFactory.createPathfinder(customConfig);

// Now you can use the pathfinder instance to find paths.
// e.g. customPathfinder.findPath(start, end);
```

By using the factory, you can easily swap out `AStarPathfinderFactory` for another implementation (like `DijkstraPathfinderFactory`, if it existed) without changing the rest of your code.

---
* **Next Step: [PathfinderConfiguration](PathfinderConfiguration)**