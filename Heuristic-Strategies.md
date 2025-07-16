The heuristic is the "educated guess" that allows the A* algorithm to find paths intelligently and efficiently. In Pathetic, the **`IHeuristicStrategy`** interface controls this logic. It defines how the pathfinder estimates the remaining distance to the goal (the H-cost) and calculates the true cost of moving between nodes (the G-cost).

You can change the pathfinder's core behavior by selecting a different strategy and tuning it with custom weights.

---

### Choosing a Built-in Strategy

Pathetic provides two built-in strategies via the `HeuristicStrategies` class. You select one in the `PathfinderConfiguration`.

#### `HeuristicStrategies.LINEAR`
This strategy calculates true linear distances.
* **Best for**: Generating the most natural and direct-looking paths.
* **Trade-off**: Can be slightly slower due to the math involved (square roots). It is the recommended default for most applications.

#### `HeuristicStrategies.SQUARED`
This strategy uses squared distances to avoid computationally expensive square root operations.
* **Best for**: Performance-critical situations where path quality is secondary to speed.
* **Trade-off**: It heavily penalizes longer distances, which can sometimes result in less intuitive or direct paths compared to the `LINEAR` strategy.

---

### Tuning with `HeuristicWeights`

Once you've chosen a strategy, you can fine-tune its behavior using `HeuristicWeights`. The heuristic value is a weighted sum of four different distance calculations. By changing the weights, you change what the pathfinder prioritizes.

* **`manhattanWeight`**: Influences the preference for grid-like movement along the primary axes.
* **`octileWeight`**: Influences the preference for diagonal movement.
* **`heightWeight`**: Penalizes changes in elevation (the Y-axis). A higher value makes the pathfinder prefer flatter routes.
* **`perpendicularWeight`**: Penalizes nodes that stray far from the direct straight line between the start and target points.

#### Example

Imagine you want a pathfinder for a wheeled robot that should strongly avoid ramps and prefer direct routes. You could use weights like this:

```java
    // Create a custom set of weights.
    // We don't care about Manhattan/Octile, but heavily penalize height changes
    // and straying from the direct path.
    HeuristicWeights customWeights = HeuristicWeights.create(0.0, 0.0, 5.0, 1.5);

    // Apply it to the configuration.
    PathfinderConfiguration config = PathfinderConfiguration.builder()
            .heuristicStrategy(HeuristicStrategies.LINEAR)
            .heuristicWeights(customWeights)
            .build();
```

---
### Creating a Custom Strategy (Advanced)

For highly specialized scenarios, you can create your own class that implements the `IHeuristicStrategy` interface. This gives you complete control over how path costs and heuristics are calculated, allowing you to design a pathfinding behavior tailored precisely to your needs.

---
* **Next Step: [Neighbor Strategies](Neighbor-Strategies)**