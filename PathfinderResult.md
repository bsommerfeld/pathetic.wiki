After you call `findPath(...)`, you receive a `CompletionStage` that will eventually complete with a `PathfinderResult` object. This object is the container for everything you need to know about the outcome of the search.

---

### Checking the Outcome

The first step is always to check if the pathfinding operation was successful. The `PathfinderResult` interface provides simple methods for this.

```java
    // Assuming 'pathfindingResult' is the CompletionStage<PathfinderResult> from findPath()
    pathfindingResult.thenAccept(result -> {
        if (result.successful()) {
            System.out.println("Path found successfully!");
            Path path = result.getPath();
            // Now you can use the path...
        } else {
            System.err.println("Pathfinding failed with state: " + result.getPathState());
            // You can still get a partial or fallback path if available
            if (result.hasFallenBack()) {
                Path partialPath = result.getPath();
                System.out.println("Using a partial fallback path with " + partialPath.length() + " steps.");
            }
        }
    });
```

The specific outcome is described by the `PathState` enum, which you can get via `result.getPathState()`. The possible states are:

* **`FOUND`**: The path was successfully found.
* **`FAILED`**: No path could be found.
* **`MAX_ITERATIONS_REACHED`**: The search was stopped because it exceeded the configured iteration limit.
* **`LENGTH_LIMITED`**: The search found a path, but it exceeded the configured length limit.
* **`FALLBACK`**: The search failed, but a partial path is available.
* **`ABORTED`**: The search was aborted externally.

---

### Working with the `Path`

The `Path` object represents the sequence of positions from the start to the end point. Since the `Path` interface extends `Iterable<PathPosition>`, the easiest way to use it is with a standard for-each loop.

```java
    Path path = result.getPath();
    System.out.println("Path has " + path.length() + " steps.");

    for (PathPosition position : path) {
        // Move your robot, character, or vehicle to this position
        myRobot.moveTo(position.getX(), position.getY(), position.getZ());
    }
```

---

### Path Manipulation

The `Path` interface also includes several powerful utility methods for transforming the path. Each of these methods returns a **new** `Path` instance.

* **`interpolate(resolution)`**: Adds more points between the original steps to create a smoother, higher-resolution path.
* **`simplify(epsilon)`**: Removes redundant intermediate points to create a simpler, lower-resolution path.
* **`join(otherPath)`**: Appends another path to the end of this one.
* **`trim(length)`**: Shortens the path to a specific number of steps from the beginning.
* **`mutatePositions(mutator)`**: Applies a custom transformation to every position in the path.

---
* **Next Step: [Pathfinder](Pathfinder)**