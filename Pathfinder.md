The Pathfinder is the workhorse. You built it in the factory, gave it a brain (Configuration), and now you use this interface to tell it where to go.

It is thread-safe (mostly), non-blocking (if you listened to us and enabled async), and ready to run.

---
### Executing a Search

The main event.

- `findPath(start, target)` Calculates the path. If you configured async, this returns immediately and computes in the background.

- `findPath(start, target, context)` **The Overload.** Use this if your NavigationPointProvider needs runtime data (like "Which team is this unit on?" or "Is the door locked for this specific player?").

```java
// Fire and forget
CompletionStage<PathfinderResult> future = pathfinder.findPath(start, target, myContext);

future.thenAccept(result -> {
    // This runs when the math is done.
    if (result.successful()) {
        moveEntity(result.getPath());
    }
});
```

---
### Controlling the Chaos

Sometimes you need to stop the car or see what the driver is doing.

* `registerPathfindingHook(hook)`: **The Spy.** Attaches a listener that triggers on every single step of the algorithm.
  * Use case: Drawing debug particles in-game to visualize the search.
  * Warning: This slows things down. Don't leave it on in production unless you hate performance.

* `abort()`: **The Kill Switch.** Requests ALL currently running searches on this Pathfinder instance to stop immediately.
  * Note: This is cooperative. The threads will stop as soon as they finish their current node

---
### Lifecycle

How to use this class without hurting yourself:

1. Build it: Get an instance from the PathfinderFactory. Keep this instance; don't create a new one for every path.

2. Hook it (Optional): Register debug hooks if you are testing.

3. Fire it: Call findPath(...).

4. Wait for it: Handle the PathfinderResult in the callback.

5. Kill it (Optional): Call abort() if the server is shutting down or the plugin is reloading.