This guide provides a minimal, complete example of how to find a path with Pathetic.

To get started, you'll work with a few core components. This guide covers the absolute essentials. For advanced topics, like providing your own environment data, please see the other pages in this wiki.

* `PathfinderFactory` Creates an instance of a specific pathfinding algorithm (e.g., A*)
* `Pathfinder` The main object that runs the pathfinding search. 
* `PathfinderConfiguration` Allows you to tune the pathfinder's behavior.
* `PathfinderResult` Contains the outcome of the search, including the final path.
* `PathPosition` Represents a position in a 3D space.

---

### Minimal Example

The following code shows how to create and run a pathfinder using the A* algorithm. This example assumes you have two points, `pos1` and `pos2`, within a graph that the pathfinder can access.

```java
// 1. Choose a pathfinding algorithm via its factory (currently only A*)
PathfinderFactory pathfinderFactory = new AStarPathfinderFactory();

// 2. Configure the pathfinder (here the default PathfinderConfiguation is used)
PathfinderConfiguration config = PathfinderConfiguration.builder().build();

// 3. Create the pathfinder instance
Pathfinder pathfinder = pathfinderFactory.createPathfinder(config);

// 4. Define the start and end points
PathPosition pos1 = new PathPosition(1, 2, 3);
PathPosition pos2 = new PathPosition(2, 3, 4);

// 5. Find a path between your start and end nodes
CompletionStage<PathfinderResult> pathfindingResult = pathfinder.findPath(pos1, pos2);

// 6. Process the result when it's ready
pathfindingResult.thenAccept(result -> {
    if (result.successful()) {
        System.out.println("Path found! It has " + result.getPath().size() + " steps.");
    } else {
        System.out.println("No path could be found.");
    }
});
```

This code will already provide you a path between pos1 and pos2.

For a more comprehensive, working example, please see [pathetic-bukkit](https://github.com/bsommerfeld/pathetic-bukkit). The Minecraft implementation of Pathetic.