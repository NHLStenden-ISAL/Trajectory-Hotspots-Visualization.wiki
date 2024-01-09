This repository contains the visualization tool for
the [Trajectory Hotspots](https://github.com/NHLStenden-ISAL/Trajectory_Hotspots) library.

The library is based off of the mathematical
paper [Algorithms for hotspot computation on trajectory data](https://dl.acm.org/doi/abs/10.1145/2525314.2525359), the
paper describes the four algorithms used in the library.

---

## Algorithms

|        | Contiguous                                                                                                                               | Non-Contiguous                                                                                                                        |
|--------|------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Radius | This algorithm finds the most dense area of sub-trajectory length within a given radius, the entire sub-trajectory has to be contiguous. | This algorithm finds the most dense area of sub-trajectory length within a given radius, the sub-trajectory can go out of the radius. |
| Length | This algorithm finds a hotspot of any size for the length provided, the entire sub-trajectory has to be contiguous.                      | This algorithm finds a hotspot of any size for the length provided, the sub-trajectory can go out of the radius.                      |

These algorithms can be combined into four different algorithms:

1. Contiguous Fixed-Radius
2. Contiguous Fixed-Length
3. Non-Contiguous Fixed-Radius
4. Non-Contiguous Fixed-Length

## Usages

- Using real world data to find a hotspot of a trajectory and visualize it.
    - This could be anything from bird migration, car traffic, whale migration, to human movement.
- Using the benchmarking tool to compare the algorithms against each other.
    - This is useful to see which algorithm is more performant and give insight into the complexity of the algorithms.
- Visualize parts of the data structure used in the library.
    - This is useful to see how the data structure works and how it's built up.

## Interesting use cases

The different algorithms could have different use cases, for example:

- Contiguous Fixed-Radius
    - This algorithm could be used to indicate a stationary car, circling bird, or a whale that is staying in a certain
      area.
- Contiguous Fixed-Length
    - This algorithm could be used to figure out where 90% of a car's driving time is spent contiguously, or where a bird is flying
      the most contiguously. This rules out long stretches of flight and primarily puts the focus on individual cities, there it will be more dense than a straight line.
- Non-Contiguous Fixed-Radius
    - This algorithm could be used to figure out a bird's nesting area or a feeding place.
- Non-Contiguous Fixed-Length
    - This algorithm could be used to figure out where a car is driving the most (or least), regardless of outliers like
      big trips.

---

Now that you're familiar with the algorithms check out the [Installation Guide](Installation) to get started.