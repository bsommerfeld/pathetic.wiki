# Advanced Usage

While Pathetic works great out of the box, it also provides a powerful configuration system to handle complex pathfinding scenarios. This guide explores these features by breaking down a detailed code example piece by piece.

### Example Configuration

The following code shows highly customized pathfinder setup, excluding the internal configurations, which we will show on their own dedicated pages.

```java
private static Pathfinder constructPathfinder() {
    PathfinderFactory pathfinderFactory = new AStarPathfinderFactory();
    PathfinderInitializer pathfinderInitializer = new PathfinderInitializerImpl();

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

    return pathfinderFactory.createPathfinder(pathfinderConfiguration, pathfinderInitializer);
}

private static CompletionStage<PathfinderResult> findPath(PathPosition start, PathPosition end) {
    Pathfinder pathfinder = constructPathfinder();
    return pathfinder.findPath(start, end, new EnvironmentContextImpl());
}
```

### Configuration Breakdown
To understand what's happening here, we'll explore each major component. We will begin with the factory that determines which algorithm to use.

- **Next Step: [AStarPathfinderFactory](AStarPathfinderFactory)**