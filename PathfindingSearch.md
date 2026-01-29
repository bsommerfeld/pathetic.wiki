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