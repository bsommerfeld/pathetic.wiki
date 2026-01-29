**The Anatomy of Success (and Your Failure)**

This interface utilizes fluent API chaining. Why? Because we don't want to see your hideous `if (result.successful())` blocks. This is Java, not your first "Hello World" assignment.

**1.** `.ifPresent(Consumer<PathfinderResult> callback)`

This is the "Happy Path." If Pathetic actually found a way through your poorly optimized map, this callback fires.

**What you get:** A PathfinderResult.

**When it happens:** When a path is found or a fallback exists.

**2.** `.orElse(Consumer<PathfinderResult> callback)`

Reality hurts. Sometimes there is no path from A to B because you spawned your NPCs inside a bedrock wall.

**When it fires:** max length reached, iteration limit reached, or the path is simply physically impossible.

**Pro-Tip:** Use this to tell your NPCs to give up instead of running in circles like headless chickens.

**3.** `.exceptionally(Function<Throwable, PathfinderResult> callback)`

If your own code inside a Processor explodes or reality collapses, this catches the shrapnel.

**Note:** Manually calling `abort()` also triggers this block with a `CancellationException`. Why? Because aborting is a failure of your plan. Deal with it.

---

**An Example for the Code-Lazy**

```java
pathfinder.findPath(start, goal, context)
    .ifPresent(result -> {
        // Path is here. Move your NPC before it grows moss.
        moveEntity(result.path());
    })
    .orElse(result -> {
        // Pathfinding failed. Likely your fault.
        log.warn("Pathfinding pathetic state: " + result.state());
    })
    .exceptionally(ex -> {
        // Something went horribly wrong. 
        ex.printStackTrace();
        return null; 
    });
```

---

`.abort()` – **The "Mercy Kill" Button**

Sometimes you realize mid-calculation that the destination no longer exists (maybe your NPC just got deleted by a Creeper).

* Call `abort()`.

* The current operation will end exceptionally.

* It returns `true` if we strangled the task in time. If it already finished, we return `false` — you were too slow.

**Why is this better than a Future?**

Because we maintain control. A standard Java `CompletableFuture` is like a dog off its leash. `PathfindingSearch` is a precision weapon. We’ve optimized the error handling and state transitions to ensure zero unnecessary objects are allocated, as long as you play by the rules.