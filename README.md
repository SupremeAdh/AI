# Dijkstra vs A* — Pathfinding Algorithm Comparison

A mini AI-course project comparing **Dijkstra's Algorithm** (uninformed search) and
**A\*** (heuristic-informed search) on a real-life-style problem: finding the
shortest route on a grid map full of obstacles (think GPS routing, robot
navigation, or game AI pathing).

We implement both algorithms, benchmark them across increasingly large maps,
and provide a live animated demo that visually shows *why* A* is faster.

![Live demo screenshot](assets/demo_screenshot.png)

## Repo structure

```
.
├── src/
│   ├── algorithms.py     # Core Dijkstra + A* implementations (Python)
│   └── benchmark.py      # Runs both across grid sizes, outputs results.csv + charts
├── demo/
│   └── pathfinding_race.html   # Animated side-by-side demo (open directly in a browser)
├── results/
│   ├── results.csv             # Raw benchmark numbers
│   ├── benchmark_chart.png     # Nodes-expanded comparison chart
│   └── runtime_chart.png       # Runtime comparison chart (log scale)
├── slides/
│   └── Dijkstra_vs_Astar.pptx  # Presentation deck used for the course submission
└── assets/
    └── demo_screenshot.png     # Screenshot used in this README
```

## The problem

Both algorithms answer the same question: *given a start point and a goal
point on a map with obstacles, what is the shortest path between them?*
This shows up in GPS navigation, robot/drone motion planning, game AI, and
network routing.

- **Dijkstra's Algorithm** always expands the node with the lowest cost-so-far.
  It has no sense of direction, so it explores outward evenly in every
  direction — like ripples in a pond — until it happens to reach the goal.
- **A\*** uses the same approach, but ranks nodes by `cost-so-far + heuristic
  estimate of remaining distance`. This "leans" the search toward the goal,
  so it explores a narrow cone instead of a wide circle.

Both are guaranteed to find the *optimal* (shortest) path. The difference is
how much of the map they have to look at to find it.

## Running the code

```bash
# Clone the repo
git clone <this-repo-url>
cd dijkstra-vs-astar

# Run a quick single-maze comparison
python3 src/algorithms.py

# Run the full benchmark (multiple grid sizes, saves results.csv + charts)
python3 src/benchmark.py
```

No external dependencies beyond `matplotlib` (only needed for `benchmark.py`):

```bash
pip install matplotlib --break-system-packages
```

## Live animated demo

Open `demo/pathfinding_race.html` directly in any browser — no server or
install needed. Click **Run the race** to watch Dijkstra (blue) and A*
(orange) search the same maze side by side in real time, then click
**New maze** to try a different obstacle layout.

## Results

On a 60×60 grid (averaged over 8 random mazes), A* expanded **~46% fewer
nodes** than Dijkstra while finding the exact same optimal path — see
`results/results.csv` and the charts in `results/` for the full breakdown
across grid sizes.

## Presentation

The slide deck used for the course presentation is in `slides/Dijkstra_vs_Astar.pptx`.

## References / further reading

- Dijkstra, E. W. (1959). *A Note on Two Problems in Connexion with Graphs.* Numerische Mathematik.
- Hart, P., Nilsson, N., & Raphael, B. (1968). *A Formal Basis for the Heuristic Determination of Minimum Cost Paths.* IEEE Transactions on SSC.
- [Red Blob Games — Introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- Cormen, Leiserson, Rivest, Stein. *Introduction to Algorithms* (CLRS), Ch. 24.
- Russell, S. & Norvig, P. *Artificial Intelligence: A Modern Approach*, Ch. 3.
