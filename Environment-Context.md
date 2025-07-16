The `EnvironmentContext` is a flexible and powerful feature for providing **dynamic, request-specific data** to the pathfinder.

It is a "marker interface," meaning it has no methods and its structure is completely up to you. You create your own class that implements this interface, fill it with any data relevant to a single pathfinding request, and pass it into the `findPath(...)` method.

---
### How It Works

1.  **Create Your Own Context Class**: Define a class that implements `EnvironmentContext`. You can add any fields and methods you need. This class acts as a "data suitcase" for a single search.
2.  **Pass It to `findPath`**: When you start a search, create an instance of your custom context class and pass it in.

---
### Example Implementation

Let's create a context for a delivery drone that has a maximum flight altitude and must be aware of the current weather.

```java
    // Your custom context class can contain any data you need.
    public class DroneFlightContext implements EnvironmentContext {

        private final double maxAltitude;
        private final String weatherCondition;

        public DroneFlightContext(double maxAltitude, String weatherCondition) {
            this.maxAltitude = maxAltitude;
            this.weatherCondition = weatherCondition;
        }

        public double getMaxAltitude() {
            return maxAltitude;
        }

        public boolean isStormy() {
            return "STORM".equals(weatherCondition);
        }
    }
```

---
### Accessing Your Context

You can access your custom context object from within any `NodeCostProcessor` or `NodeValidationProcessor`. This allows your custom logic to react to dynamic data.

```java
    // This validator prevents the drone from flying too high.
    public class AltitudeValidator implements NodeValidationProcessor {
        @Override
        public boolean isValid(NodeEvaluationContext context) {
            // 1. Get the generic EnvironmentContext.
            EnvironmentContext envContext = context.getEnvironmentContext();

            // 2. Check and cast it to your specific implementation.
            if (envContext instanceof DroneFlightContext) {
                DroneFlightContext droneContext = (DroneFlightContext) envContext;
                double currentAltitude = context.getCurrentPathPosition().getY();
                return currentAltitude <= droneContext.getMaxAltitude();
            }

            return true; // No context of this type, so no restriction.
        }
    }
```
---
### Usage in a NavigationPointProvider

Your `NavigationPointProvider` also receives the `EnvironmentContext`. This allows you to change the **fundamental properties** of a navigation point based on dynamic data. For example, a point in your world might be considered "traversable" for one request but "non-traversable" for another.

#### Example

Let's say a specific drone model can't fly in stormy weather. Your provider can use the `DroneFlightContext` to mark all points as non-traversable if the weather is bad.

```java
    public class DroneWorldProvider implements NavigationPointProvider {
        @Override
        public NavigationPoint getNavigationPoint(PathPosition position, EnvironmentContext context) {

            // Check if the context is a DroneFlightContext
            if (context instanceof DroneFlightContext) {
                DroneFlightContext droneContext = (DroneFlightContext) context;

                // If the weather is stormy, no points are traversable for this drone.
                if (droneContext.isStormy()) {
                    return () -> false; // Return a non-traversable navigation point
                }
            }

            // Otherwise, proceed with normal traversability checks...
            // e.g., return () -> !MyWorld.isSolidBlock(position);
            return () -> true;
        }
    }
```
---

You would then start the search like this:

```java
    // Create an instance of your custom context for this specific search.
    EnvironmentContext currentContext = new DroneFlightContext(200.0, "CLEAR");

    // Pass it to the pathfinder.
    pathfinder.findPath(start, end, currentContext);
```

---
* **Next Step: [Path Position](Path-Position)**