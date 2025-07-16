The `PathfinderInitializer` is an advanced interface for performing complex setup on a `Pathfinder` instance *after* it has been created by the factory but *before* it's returned to your code.

Most use cases are covered by the `PathfinderConfiguration`. You should only need an initializer for highly specialized scenarios.

---
### When to Use an Initializer

You should consider using a `PathfinderInitializer` when:

* **Wiring Complex Dependencies**: You need to establish a connection between different processors. For example, one processor might need a direct reference to another to share data, which can't be configured through the simple list in `PathfinderConfiguration`.
* **Registering Listeners**: You want to attach progress listeners or other event-based hooks to the `Pathfinder` instance itself.
* **Dependency Injection Integration**: You need a hook to allow a dependency injection framework (like Spring or Guice) to inject dependencies into the pathfinder or its components.

---

### Example: Connecting Processors

Imagine you have a `DataCacheProcessor` that collects data during a search and a `LoggingProcessor` that needs to log the cache's statistics when the search is complete. The initializer is the perfect place to give the logger a reference to the cache.

First, define your processors:

```java
    public class DataCacheProcessor implements NodeCostProcessor {
        // ... caching logic ...
        public String getCacheStats() {
            return "Cache hit rate: 95%";
        }
    }

    public class LoggingProcessor implements NodeCostProcessor {
        private DataCacheProcessor cache; // We need to set this

        public void setCache(DataCacheProcessor cache) {
            this.cache = cache;
        }

        @Override
        public void finalizeSearch(SearchContext context) {
            if (cache != null) {
                System.out.println("Search complete. " + cache.getCacheStats());
            }
        }
    }
```

Next, create the initializer to connect them:

```java
    public class MyCustomInitializer implements PathfinderInitializer {
        @Override
        public void initialize(Pathfinder pathfinder, PathfinderConfiguration configuration) {
            // Find the instances of our processors from the configuration
            DataCacheProcessor cache = configuration.getNodeCostProcessors().stream()
                .filter(p -> p instanceof DataCacheProcessor)
                .map(p -> (DataCacheProcessor) p)
                .findFirst().orElse(null);

            LoggingProcessor logger = configuration.getNodeCostProcessors().stream()
                .filter(p -> p instanceof LoggingProcessor)
                .map(p -> (LoggingProcessor) p)
                .findFirst().orElse(null);

            // If both were found, wire them together
            if (cache != null && logger != null) {
                logger.setCache(cache);
            }
        }
    }
```

Finally, you use the factory with both the configuration and the initializer:

```java
    PathfinderFactory factory = new AStarPathfinderFactory();
    PathfinderConfiguration config = PathfinderConfiguration.builder()
        .nodeCostProcessors(List.of(new DataCacheProcessor(), new LoggingProcessor()))
        .build();

    // The initializer will run automatically during creation
    Pathfinder pathfinder = factory.createPathfinder(config, new MyCustomInitializer());
```

* **Next Step: [Pathfinder Hooks](Pathfinder-Hooks)**