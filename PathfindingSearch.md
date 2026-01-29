Stop thinking in blocking calls. We didn't build this library for you to sit around waiting for a return value like it's 1995. `PathfindingSearch` is an asynchronous handle — a promise that the engine will deliver results while your server actually does something useful.

### The Anatomy of Success (and Your Failure)

We use fluent API chaining because your code should read like a story, not a stack of nested `if` statements.

**1. `.ifPresent(Consumer<PathfinderResult> callback)`** The "Happy Path." If Pathetic found a way through your map, this fires.
* **What you get:** A `PathfinderResult` containing the node list.
* **When it happens:** On a successful path find or a valid fallback.

**2. `.orElse(Consumer<PathfinderResult> callback)`** Reality check. Sometimes there is no path because you’ve boxed your NPCs into a corner.
* **When it fires:** Max length reached, iteration limits hit, or the destination is physically unreachable.

**3. `.exceptionally(Function<Throwable, PathfinderResult> callback)`** The safety net. If your custom logic explodes or the engine is interrupted, this catches the shrapnel.
* **Note:** Calling `abort()` triggers this with a `CancellationException`. Aborting a search is an intentional failure; handle it here.

---

### Implementation for the Pragmatic

```java
pathfinder.findPath(start, goal, context)
    .ifPresent(result -> {
        // Path found. Move the entity.
        moveEntity(result.path());
    })
    .orElse(result -> {
        // Search failed. Check the state to see why.
        log.warn("Pathfinding failed with state: " + result.state());
    })
    .exceptionally(ex -> {
        // Something broke. Probably your Processor.
        ex.printStackTrace();
        return null; 
    });
```

---

### .abort() – The "Mercy Kill" Button

If a target dies, a player teleports, or the world simply ends, calculating the rest of the path is a pathetic waste of cycles. 

* **Action:** Call `abort()` to kill the operation immediately.
* **Outcome:** The operation terminates, freeing up the engine's focus for something that actually matters.
* **Return:** Returns `true` if we strangled the task in time. If it already finished, you get `false`. You were too slow.

### Why not just use CompletableFuture?

A `CompletableFuture` is a generic tool for people who like bloated overhead. `PathfindingSearch` is a specialized weapon. We've stripped out the garbage to ensure zero unnecessary object allocations during state transitions. We don't just "calculate" paths; we manage the lifecycle of the search to protect your hardware from your own ambition.