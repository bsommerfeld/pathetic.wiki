This is an interface for executing logic in the limbo state: After the Factory creates the Pathfinder, but before it hands it to you.

It allows you to wire up internal components that are too complex for the standard Configuration Builder.

---
### When to use this

- Dependency Injection: You need to inject services into your processors after creation.

- Auto-Discovery: You want to scan your configuration and automatically register Listeners or Hooks based on what processors are present.

- Complex Wiring: You need Component A to know about Component B, but both are created dynamically.

---

### The "Trojan Horse" Example

Scenario: You want to configure a PathfinderHook (Visualization) purely through the PathfinderConfiguration object, so your architecture remains clean.

Since the Config only accepts Processors, we wrap the Hook inside a dummy processor (The Trojan Horse), and use the Initializer to unpack it and register it.

### 1. The Smuggler

Create a processor that does nothing but hold your Hook.

```java
// The actual hook
public class VisualizationHook implements PathfinderHook {
    @Override
    public void onPathfindingStep(PathfindingContext context) {
        // Draw particles, log output, etc.
    }
}

// The Trojan Horse
public class HookHolderProcessor implements NodeValidationProcessor {
    public final PathfinderHook hook;

    public HookHolderProcessor(PathfinderHook hook) {
        this.hook = hook;
    }

    @Override
    public boolean isValid(NodeEvaluationContext context) {
        // Pass through. We aren't here to validate, we are here to smuggle.
        return true;
    }
}
```

### 2. The Unpacker (Initializer)

The Initializer scans the config, finds the horse, and lets the soldiers out.

```java
public class HookRegisteringInitializer implements PathfinderInitializer {
    @Override
    public void initialize(Pathfinder pathfinder, PathfinderConfiguration configuration) {
        // Scan for the Trojan Horse
        configuration.getNodeValidationProcessors().stream()
            .filter(p -> p instanceof HookHolderProcessor)
            .map(p -> (HookHolderProcessor) p)
            .forEach(holder -> {
                // Register the hook properly
                pathfinder.registerPathfindingHook(holder.hook);
            });
    }
}
```

### 3. Execution

Wire it all together.

```java
PathfinderFactory factory = new AStarPathfinderFactory();

// Pack the horse
PathfinderConfiguration config = PathfinderConfiguration.builder()
    .nodeValidationProcessors(List.of(new HookHolderProcessor(new VisualizationHook())))
    .build();

// The factory runs the Initializer automatically before returning
Pathfinder pathfinder = factory.createPathfinder(config, new HookRegisteringInitializer());
```

* **Next Step: [Pathfinder Hooks](Pathfinder-Hooks)**