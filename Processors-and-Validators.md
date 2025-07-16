Pathetic uses a processing "pipeline" to evaluate each potential step in a path. By creating your own **Processors**, you can inject custom logic directly into the pathfinder's decision-making process. This is the primary way to teach the pathfinder about the unique rules of your environment.

There are two main types of processors:
* **`NodeValidationProcessor`**: Acts as a gatekeeper, deciding if a move is **allowed** or **disallowed**.
* **`NodeCostProcessor`**: Acts as a toll booth, adding **extra cost** to a move.

---

### `NodeValidationProcessor`

A `NodeValidationProcessor` determines if a node is valid. If **any** validation processor in the pipeline returns `false`, the node is immediately rejected and will not be part of the final path. This is perfect for defining impassable terrain or situational restrictions.

#### Example: Creating a Validator

Imagine a warehouse robot that cannot enter aisles currently occupied by human workers for safety reasons. You could create a validator to enforce this rule:

```java
// This validator checks if a warehouse aisle is currently occupied.
public class OccupiedAisleValidator implements NodeValidationProcessor {
  @Override
  public boolean isValid(NodeEvaluationContext context) {
    // Assume you have a way to check the status of a location.
    Aisle aisle = WarehouseLayout.getAisleAt(context.getCurrentPathPosition());
    return !aisle.isOccupiedByWorker();
  }
}
```

---

### The `Validators` Utility Class

Writing individual validators is simple, but combining them is where the real power lies. The `Validators` utility class provides factory methods to build complex rules from simple ones using boolean logic.

* **`Validators.allOf(...)`**: Succeeds only if **all** child validators succeed (AND logic).
* **`Validators.anyOf(...)`**: Succeeds if **at least one** child validator succeeds (OR logic).
* **`Validators.noneOf(...)`**: Succeeds only if **all** child validators fail (NOR logic).
* **`Validators.not(...)`**: Inverts the result of a single validator (NOT logic).

#### Example: Combining Validators

Let's create a rule for a warehouse robot where an aisle is only valid if it is wide enough for the robot to pass AND is not currently occupied by a worker.

```java
// Assume we have an AisleWidthValidator that checks if an aisle is wide enough.
NodeValidationProcessor isWideEnough = new AisleWidthValidator();
NodeValidationProcessor isNotOccupied = new OccupiedAisleValidator();

// Combine them: The aisle must be wide enough AND not occupied.
NodeValidationProcessor combinedRule = Validators.allOf(isWideEnough, isNotOccupied);

// You would then pass `combinedRule` to the pathfinder configuration.
```

---

### `NodeCostProcessor`

A `NodeCostProcessor ` adds extra cost to a move without outright forbidding it. This allows you to influence the pathfinder's preferences. For example, you can make a warehouse robot prefer main corridors over busy operational zones by making the busy zones more "expensive" to travel through. The costs from all processors are added together.

#### Example: Creating a Cost Processor

This processor adds a small cost for moving through a "HighTrafficZone", making the robot prefer quieter routes when available.

```java
// This processor makes high-traffic zones less desirable.
public class HighTrafficZoneCostProcessor implements NodeCostProcessor {
  @Override
  public Cost calculateCostContribution(NodeEvaluationContext context) {
    ZoneType zone = WarehouseLayout.getZoneTypeAt(context.getCurrentPathPosition());
    if (zone == ZoneType.HIGH_TRAFFIC) {
      // Add 5 extra cost units for moving through a busy zone.
      return Cost.of(5.0);
    }
    // Otherwise, add no extra cost.
    return Cost.ZERO;
  }
}
```
---

### Understanding Context

All processors receive a `NodeEvaluationContext` object. This object is your window into the current state of the search, providing access to:

* **`getCurrentPathPosition()`**: The node currently being evaluated.
* **`getPreviousPathPosition()`**: The node from which we are moving.
* **Costs**: Access to the path cost so far (`g-cost`) and the estimated remaining cost (`h-cost`).
* **`getSearchContext()`**: Access to the global context for the entire search operation, including the start/end nodes and the shared data map.

---

### Putting It All Together

Finally, you register your custom processors in the `PathfinderConfiguration`:

```java
    NodeValidationProcessor myValidationRule = ...
    NodeCostProcessor myCostRule = ...

    PathfinderConfiguration config = PathfinderConfiguration.builder()
        .nodeValidationProcessors(List.of(myValidationRule))
        .nodeCostProcessors(List.of(myCostRule))
        .build();
```

---
- **Next Step: [NavigationPointProvider & NavigationPoint](NavigationPointProvider-and-NavigationPoint)**