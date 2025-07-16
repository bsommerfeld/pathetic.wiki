## PathfinderConfiguration 🛠️

The `PathfinderConfiguration` class is the central hub for tuning the pathfinder's behavior. You create an instance using its builder, allowing you to chain together only the settings you wish to change from their defaults.

```java
    PathfinderConfiguration pathfinderConfiguration = PathfinderConfiguration.builder()
            .async(true)
            .fallback(true)
            .maxIterations(1_000_000)
            .maxLength(200)
            .heuristicWeights(HeuristicWeights.create(0.5, 1, 0.7, 0.3))
            .negativeCostsAllowed(false)
            .neighborStrategy(NeighborStrategies.DIAGONAL_3D)
            .heuristicStrategy(HeuristicStrategies.SQUARED)
            .nodeCostProcessors(List.of(new BasicCostProcessor()))
            .nodeValidationProcessors(List.of(Validators.not(new BasicValidator())))
            .provider(new NavigationPointProviderImpl())
            .build();
```

---

### Performance & Safety

These options control the execution and resource limits of the pathfinding process.

* **`maxIterations(int)`**
    A safeguard to prevent excessively long or infinite searches. The pathfinder will stop after this many steps.
    * **Default**: `5000`

* **`maxLength(int)`**
    The maximum allowed length of the final path. Use this to prevent searches for paths that are too long to be useful. A value of `0` means no limit.
    * **Default**: `0`

* **`async(boolean)`**
    If `true`, the pathfinding calculation runs in a separate thread, which can improve your application's responsiveness.
    * **Default**: `false`

* **`fallback(boolean)`**
    If `true` and a path cannot be completed, the algorithm will return the best partial path it found instead of failing completely.
    * **Default**: `true`

---

### Algorithm Behavior

These settings directly influence how the pathfinding algorithm calculates the path.

* **`neighborStrategy(INeighborStrategy)`**
    Defines the valid moves from any given node. You can specify cardinal directions only, diagonals, or even custom movement patterns.
    * **Default**: `NeighborStrategies.VERTICAL_AND_HORIZONTAL`

* **`heuristicStrategy(IHeuristicStrategy)`**
    The formula used to estimate the distance from a node to the final destination. Common choices include Manhattan, Diagonal, and Euclidean distances.
    * **Default**: `HeuristicStrategies.LINEAR`

* **`heuristicWeights(HeuristicWeights)`**
    Applies weights to different factors within the heuristic calculation, allowing you to express preferences (e.g., prefer flatter terrain over shorter distances).
    * **Default**: `HeuristicWeights.DEFAULT_WEIGHTS`

* **`negativeCostsAllowed(boolean)`**
    If `true`, allows nodes to have negative costs, which can represent rewards or preferences. **Note:** This can break the optimality guarantees of algorithms like A*.
    * **Default**: `false`

---

### Environment & Custom Logic

These options define how the pathfinder interacts with your environment and applies custom rules.

* **`provider(NavigationPointProvider)`**
    The core component that connects the pathfinder to your environment. It's responsible for providing information about each position or node.
    * **Default**: A provider that treats all points as valid.

* **`nodeValidationProcessors(List<NodeValidationProcessor>)`**
    A list of custom rules that run to determine if a node is valid and can be included in a path (e.g., checking if a position is blocked or inside a restricted zone).
    * **Default**: Empty list.

* **`nodeCostProcessors(List<NodeCostProcessor>)`**
    A list of custom rules that apply additional costs to nodes. This is useful for making certain types of terrain (like swamps or hills) "more expensive" to travel through.
    * **Default**: Empty list.

---

### Internal Optimizations (Advanced)

These are low-level parameters that tune the performance and memory usage of the pathfinder's internal data structures.

* **`gridCellSize(int)`**
    The size of grid cells used for the "closed set" optimization, which groups nodes into regions for faster lookups.
    * **Default**: `12`

* **`bloomFilterSize(int)`**
    The size of the Bloom filter used within each grid region. A larger size reduces the chance of false positives but uses more memory.
    * **Default**: `1000`

* **`bloomFilterFpp(double)`**
    The desired "false positive probability" for the Bloom filter, typically a small value like 0.01 (1%). A lower value requires a larger filter.
    * **Default**: `0.01`

---
* **Next Step: [Processors & Validators](Processors-and-Validators)**