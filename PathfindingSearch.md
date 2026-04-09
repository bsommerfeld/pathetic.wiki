Stop thinking in blocking calls. We didn't build this library for you to sit around waiting for a return value like it's 1995. `PathfindingSearch` is an asynchronous handle — a promise that the engine will deliver results while your server actually does something useful.

### The Anatomy of Success (and Your Failure)

We use fluent API chaining because your code should read like a story, not a stack of nested `if` statements.

**1. `.ifPresent(Consumer<PathfinderResult> callback)`** The "Happy Path." If Pathetic found a way through your map, this fires.
* **What you get:** A `PathfinderResult` containing the node list.
* **When it happens:** On a successful path find or a valid fallback.

**2. `.orElse(Consumer<PathfinderResult> callback)`** Reality check. Sometimes there is no path because you’ve boxed your NPCs into a corner.
* **When it fires:** Max length reached, iteration limits hit, or the destination is physically unreachable.
* **Note:** Calling `abort()` triggers this. Aborting a search is an intentional failure; handle it here.


**3. `.exceptionally(Function<Throwable, PathfinderResult> callback)`** The safety net. If your custom logic explodes or the engine is interrupted, this catches the shrapnel.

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

* **Action:** Call `abort()` to kill the operation cooperative.
* **Outcome:** The operation terminates, freeing up the engine's focus for something that actually matters.

### Why not just use CompletableFuture?

A `CompletableFuture` is a generic tool for people who like bloated overhead. `PathfindingSearch` is a specialized weapon. We've stripped out the garbage to ensure zero unnecessary object allocations during state transitions. We don't just "calculate" paths; we manage the lifecycle of the search to protect your hardware from your own ambition.

---

### For the Impatient (and the Stubborn)

If you still don't trust the concept of callbacks, or if you're determined to micromanage the engine's execution loop, fine. We included these methods to appease you. Just don't blame us when your codebase devolves into a polling nightmare.

#### done()
Want to waste CPU cycles interrogating the search state every single tick because you have trust issues? Be our guest. This returns true the millisecond the operation is finished - whether it succeeded, failed, or was violently aborted. It means the engine is done with it, not that you actually got what you wanted.

#### result()
For those who refuse to use our fluent API and would rather manually juggle outcomes. This returns an Optional<PathfinderResult>. If you query it while the engine is still doing the heavy lifting, you get an empty Optional. It's a great way to handle any result state without dedicated callbacks, provided you enjoy manually spamming this in a scheduler.

#### resultBlocking()
The nuclear option. If you genuinely believe calculating this specific path is more important than the survival of your entire server ecosystem, call this. It will hijack and block the current thread indefinitely until the engine delivers a result. Congratulations, you've successfully bypassed our asynchronous architecture and time-traveled back to 1995. Enjoy the lag spikes.