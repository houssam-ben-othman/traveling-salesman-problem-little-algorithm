# Traveling Salesman solver: Little's branch and bound

Given a list of cities and the cost of traveling between them, what is the cheapest route that visits every city once and comes back to the start?

This C# project finds the **optimal** route, not an approximation, using Little's algorithm.

## What it includes

- **An exact solver** for symmetric and asymmetric costs (going from A to B can cost more than going back).
- **Our own graph and matrix classes**, with no external graph library.
- **MySQL storage**, to save and reload graphs and tours.
- **A unit test suite** covering the matrix, the graph, the solver and the storage.

## How the algorithm works

Trying every route quickly becomes impossible: 15 cities already give more than 43 billion possible tours when costs are symmetric. Little's algorithm avoids exploring most of them.

1. **Reduce the matrix.** Subtract the smallest value of each row, then of each column. The total removed is a lower bound: no route can cost less.
2. **Choose a segment.** Among the zeros of the matrix, take the one with the highest *regret*, meaning the one that would cost the most to avoid.
3. **Branch.** Explore two cases: routes that use this segment, and routes that do not. Segments that would close the loop too early are forbidden.
4. **Prune.** If the lower bound of a branch is already as high as the best route found, drop the whole branch.

```text
          1. Reduce the cost matrix
                     |
                     v
     2. Can this branch beat the best tour?
          |                       |
          NO                     YES
          |                       |
          v                       v
   Drop the branch     3. Only one segment left?
                          |                 |
                         YES                NO
                          |                 |
                          v                 v
                 Complete the tour   4. Pick a segment
                                            |
                                            v
                                 Try WITH it and WITHOUT it
                                 (back to step 1 for each)
```

In the worst case the problem stays exponential. Pruning reduces the work, it does not remove that limit.

## Example

One of the tests uses six French cities, with straight-line distances in km. The solver must find the optimal tour: **2,437 km**.

## Getting started

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/houssam-ben-othman/traveling-salesman-problem-little-algorithm.git
cd traveling-salesman-problem-little-algorithm/TourneeFutee
dotnet test --filter "FullyQualifiedName~LittleTests"
```

The storage tests also need a local MySQL server. Create a `tourneefutee_test` database, run `DataBase Tournee Futee/init_db.sql` in it, set your own credentials at the top of `PersistanceTestsMAJ2.cs`, then run `dotnet test`.

## Using the solver

```csharp
var graph = new Graph(directed: false);

graph.AddVertex("A");
graph.AddVertex("B");
graph.AddVertex("C");

graph.AddEdge("A", "B", 10);
graph.AddEdge("B", "C", 15);
graph.AddEdge("A", "C", 20);

Tour best = new Little(graph).ComputeOptimalTour();
Console.WriteLine(best.Cost); // 45
```

## Project structure

| Path | Role |
|---|---|
| `TourneeFutee/TourneeFutee/Little.cs` | The branch and bound solver |
| `TourneeFutee/TourneeFutee/Graph.cs` | Graph, stored as an adjacency matrix |
| `TourneeFutee/TourneeFutee/Matrix.cs` | Resizable matrix |
| `TourneeFutee/TourneeFutee/Tour.cs` | A tour and its cost |
| `TourneeFutee/TourneeFutee/ServicePersistanceAcompleter.cs` | MySQL storage |
| `TourneeFutee/TourneeFutee.Tests/` | Unit tests |
| `DataBase Tournee Futee/` | Database script and Paris metro data |

## Next step: the Paris metro

The repository includes the stations of the 16 Paris metro lines, with travel times for lines 1 and 2 only. This data is not connected to the solver yet.
The goal is to answer a concrete question: what is the fastest metro route to visit a list of Paris landmarks and come back?

## Credits

Originally a team project at ESILV with Maxime Coulonval and Rafiou Camara.

I wrote most of the graph and matrix classes, and about half of the solver and the storage layer. I made 36 of the 73 commits: see the [full commit history](https://github.com/houssam-ben-othman/PSI/commits/main).
