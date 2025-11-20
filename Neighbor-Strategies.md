This defines how an entity moves.

A* works by expanding "neighbors". The Neighbor Strategy tells the pathfinder which nodes are considered neighbors. Do you walk like a rook (Cardinal)? Like a queen (Diagonal)? Or do you teleport 5 blocks at a time?

---
### Built-in Strategies

We included the two most common ones so you don't have to write vector math.

- VERTICAL_AND_HORIZONTAL **(The Rook)**

  - Movement: 6 Directions (Up, Down, North, South, East, West).

  - Use Case: Old-school RPGs, pipes, or entities that can't cut corners.

  - Math: Manhattan distance.

- DIAGONAL_3D **(God Mode)**

  - Movement: 26 Directions. Connects to every single block touching the current one (corners and edges included).

  - Use Case: Spectator cameras, flying entities, swimming.

  - Warning: Checks 26 nodes per step instead of 6. Slightly heavier on the CPU, but finds smoother paths.

---
### Custom Strategies (Do it yourself)

INeighborStrategy is a functional interface. It just wants a list of PathVector offsets. You can define anything here. Knight jumps (Chess)? Teleportation? 2D-only movement?

#### Example: The "Tank" (Flat Plane)

A tank drives on the ground (X/Z) and can cut corners (Diagonal), but it can't fly (Y).

```java
// No class needed. Just a lambda.
INeighborStrategy flatDiagonalStrategy = () -> List.of(
    // Cardinal
    new PathVector(1, 0, 0), new PathVector(-1, 0, 0),
    new PathVector(0, 0, 1), new PathVector(0, 0, -1),
    // Diagonals
    new PathVector(1, 0, 1), new PathVector(-1, 0, -1),
    new PathVector(1, 0, -1), new PathVector(-1, 0, 1)
);
```
---
### Hack: Path Density (Step Size)

Here is a pro-tip: **The vectors don't have to be length 1.0.**

- High Precision (< 1.0): Use vectors like 0.5. The pathfinder will check sub-grid positions.

  - Result: Extremely smooth, high-resolution paths.

  - Cost: Heavy performance hit (more steps to cover the same distance).

- Low Density (> 1.0): Use vectors like 5.0. The pathfinder "jumps" 5 blocks at a time.

  - Result: Lightning-fast long-distance searches.

  - Risk: Might jump over a thin wall or miss a narrow door.

---

### Configuration

Plug it in.

```java
PathfinderConfiguration config = PathfinderConfiguration.builder()
    // Built-in
    .neighborStrategy(NeighborStrategies.DIAGONAL_3D)
    // OR Custom
    .neighborStrategy(flatDiagonalStrategy)
    .build();
```