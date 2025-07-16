Separate from the processor pipeline, Pathetic provides a `PathfinderHook` system for **observing** the pathfinding process in real-time.

Unlike `Processors`, which modify the outcome of the search by adding costs or invalidating nodes, hooks are listeners. They are called on every single step of the algorithm but cannot directly influence the final path.

---
### When to Use a Hook

Hooks are ideal for tasks that need to monitor the search as it happens, such as:

* **Visualizing the Search**: The primary use case. You can use a hook to render the algorithm's progress, showing which nodes are being explored in your UI.
* **Reporting Progress**: Updating a loading bar or status message (e.g., "Checked 1,000 nodes...").
* **Collecting Metrics**: Gathering detailed statistics on the search for debugging or performance analysis.
* **Advanced Cancellation**: Implementing complex logic to abort a search based on external events.

---
### How to Use Hooks

#### 1. Implement the `PathfinderHook` Interface
First, create a class that implements `PathfinderHook`. The `onPathfindingStep` method will be executed for each node the algorithm evaluates.

```java
    // A simple hook that logs the search progress every 100 steps.
    public class ProgressLoggingHook implements PathfinderHook {
        private int stepCount = 0;

        @Override
        public void onPathfindingStep(PathfindingContext context) {
            stepCount++;
            if (stepCount % 100 == 0) {
                System.out.println(
                    "Pathfinder at depth " + context.getDepth() +
                    " after " + stepCount + " steps."
                );
            }
        }
    }
```

#### 2. Register the Hook
After you create your `Pathfinder` instance, register your hook with it. The hook will then be active for all subsequent `findPath` calls on that instance.

```java
    // After creating your pathfinder...
    Pathfinder pathfinder = myFactory.createPathfinder(config);
    pathfinder.registerPathfindingHook(new ProgressLoggingHook());

    // Now, when you call findPath(), the hook will fire on each step.
    pathfinder.findPath(start, end);
```

---
### Aborting a Search

The `Pathfinder` interface also provides an `abort()` method. Calling this requests all running searches on that specific pathfinder instance to stop. This is a "cooperative" action, meaning the search will terminate as soon as the algorithm checks the abort flag, resulting in a `PathState.ABORTED`.

```java
    // You can call this from another thread to stop a long-running search.
    pathfinder.abort();
```