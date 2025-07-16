## NavigationPoint & Provider: Connecting Your World 🔗

To use Pathetic with your own environment, you must implement two key interfaces. Together, they form the bridge between your world's data and the pathfinding engine.

* **`NavigationPoint`**: Represents the properties of a **single, specific location** in your 3D world.
* **`NavigationPointProvider`**: Acts as a **translator or adapter** that the pathfinder uses to request information about any given location.

You must provide your own implementation of these interfaces to tell the pathfinder how to see and understand your environment.

---

### The `NavigationPoint` Interface

A `NavigationPoint` is a simple data object. Its only required method is `isTraversable()`, which tells the pathfinder if a location can even be considered as part of a path.

---

### The `NavigationPointProvider` Interface

The `NavigationPointProvider` is the main bridge. Its job is to take a 3D position from the pathfinder and return a corresponding `NavigationPoint` with the correct information. You will implement the `getNavigationPoint(...)` method to contain this logic.

---

### Implementation Example

Let's imagine your environment is a simple 3D grid represented by a `char[][][]`, where `'.'` is open air and `'X'` is a solid block.

First, you would create a concrete `NavigationPoint` implementation:

```java
    // This class holds the information for a single voxel in our grid.
    public class VoxelNavigationPoint implements NavigationPoint {
        private final char voxelType;

        public VoxelNavigationPoint(char voxelType) {
            this.voxelType = voxelType;
        }

        // A voxel is only traversable if it's not a solid block ('X').
        @Override
        public boolean isTraversable() {
            return voxelType != 'X';
        }
    }
```

Next, you implement the `NavigationPointProvider` to connect your grid data to the `VoxelNavigationPoint`:

```java
    // This provider knows how to read our char[][][] grid.
    public class VoxelProvider implements NavigationPointProvider {
        private final char[][][] worldGrid;

        public VoxelProvider(char[][][] worldGrid) {
            this.worldGrid = worldGrid;
        }

        @Override
        public NavigationPoint getNavigationPoint(PathPosition position, EnvironmentContext context) {
            // Get the coordinates from the PathPosition.
            int x = position.getX();
            int y = position.getY();
            int z = position.getZ();

            // Check array bounds.
            if (x < 0 || x >= worldGrid.length ||
                y < 0 || y >= worldGrid[0].length ||
                z < 0 || z >= worldGrid[0][0].length) {
                // Return a non-traversable point for out-of-bounds positions.
                return new VoxelNavigationPoint('X');
            }

            // Return a new navigation point based on the character in our 3D grid.
            return new VoxelNavigationPoint(worldGrid[x][y][z]);
        }
    }
```

---
### Configuring the Provider

Finally, you tell the pathfinder to use your custom provider through the `PathfinderConfiguration`:

```java
    // 1. Create an instance of your 3D world data.
    char[][][] myWorldGrid = new char[10][10][10]; // A 10x10x10 cube
    // ... code to fill the grid with '.' and 'X' ...
    myWorldGrid[5][5][5] = 'X'; // Place a solid block in the middle.


    // 2. Create an instance of your provider.
    NavigationPointProvider myProvider = new VoxelProvider(myWorldGrid);

    // 3. Set it in the configuration.
    PathfinderConfiguration config = PathfinderConfiguration.builder()
        .provider(myProvider)
        .build();
```

---
* **Next Step: [PathfinderResult](PathfinderResult)**