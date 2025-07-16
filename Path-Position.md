The `PathPosition` class is the fundamental data object for location in the Pathetic library. It represents a specific point in 3D space using `double` coordinates, which allows for sub-grid precision.

---
### Key Concepts

Understanding two key design principles is essential for using `PathPosition` effectively.

#### Immutability
A `PathPosition` object is **immutable**. Methods that appear to modify it, such as `add()`, `subtract()`, or `setX()`, do not change the original object. Instead, they always create and return a **new** `PathPosition` instance with the updated values.

```java
    PathPosition initialPos = new PathPosition(10, 20, 30);
    PathPosition newPos = initialPos.add(0, 5, 0); // initialPos is still (10, 20, 30)

    // newPos is now (10, 25, 30)
```

#### Equality (`equals` and `hashCode`)
Two `PathPosition` objects are considered **equal** if they are within the same **1x1x1 unit block**. The `equals()` and `hashCode()` methods are based on the *floored* integer coordinates (`getFlooredX()`, etc.), not the exact double values.

This means `new PathPosition(10.2, 20.8, 30.5)` is considered equal to `new PathPosition(10.9, 20.1, 30.9)`. This is important when using positions as keys in a `HashMap` or elements in a `HashSet`.

---
### Common Operations

The class provides a rich set of utility methods for common tasks.

* **Calculating Distances**: The class provides several methods for calculating distance, each with a different use case. Use `distance()` for true Euclidean distance, `distanceSquared()` for fast comparisons without a costly square root, and `manhattanDistance()` or `octileDistance()` for grid-based heuristic calculations.

* **Vector Math**: You can perform simple vector arithmetic using the `add()` and `subtract()` methods. You can also convert a position to and from a `PathVector` using `toVector()` to perform more complex operations.

* **Working with Grid Blocks**: Methods like `floor()`, `mid()`, and `isInSameBlock()` make it easy to align positions with the unit grid or check if two points are in the same block.

* **Interpolation**: The `interpolate()` method allows you to find a point at any fraction of the distance between two positions, which is useful for smoothing paths.

---
* **Next Step: [Heuristic Strategies](Heuristic-Strategies)**