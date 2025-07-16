The `Pathfinder` is the central interface you'll use to execute a search. You get an instance of a `Pathfinder` from a `PathfinderFactory`, and it comes pre-configured with all the strategies, providers, and processors you've defined.

---
### Executing a Search

The primary action of the `Pathfinder` is to find a path between two points.

* **`findPath(start, target)`**: This is the main method you will call. It kicks off the search process.
* **Dynamic Context**: For searches that require temporary or request-specific data, you can use the overload that accepts an `EnvironmentContext`.

```java
    // Example of starting a search
    CompletionStage<PathfinderResult> resultFuture = pathfinder.findPath(startPos, endPos, myDynamicContext);

    resultFuture.thenAccept(result -> {
        // ... handle the result ...
    });
```

---
### Controlling the Search

The `Pathfinder` interface also provides methods to manage and observe the search process.

* **`registerPathfindingHook(hook)`**: Attaches a listener that is called on every single step of the algorithm. This is useful for visualizing the search or reporting progress. For details, see **[Pathfinder Hooks](Pathfinder-Hooks)**.

* **`abort()`**: Requests all currently running searches on this pathfinder instance to stop. The abortion is cooperative, meaning the search will end as soon as the algorithm's main loop checks the abort flag.

---
### Typical Lifecycle

The standard flow for using a `Pathfinder` is:
1.  Create a `Pathfinder` instance using a `PathfinderFactory`.
2.  (Optional) Register any `PathfinderHook`s to observe the process.
3.  Call `findPath(...)` to begin the search.
4.  Handle the `PathfinderResult` asynchronously when the `CompletionStage` completes.
5.  (Optional) Call `abort()` from another thread if the search needs to be cancelled prematurely.

---
* **Next Step: [Environment Context](Environment-Context)**