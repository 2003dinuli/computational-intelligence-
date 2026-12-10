
SIT215 Computational Intelligence — Assignment 3
Integrated Intelligent System Project


Student Name  : Wickramasinghege Dinuli Thiranja Wickramasinghe
Student ID    : S224008466
Submission    : Week 12 — 31 May 2026

FILES INCLUDED IN SUBMISSION
----------------------------------------------------------------
1. S224008466_assign3integratedsystem_report.pdf  — Main report
2. S224008466.ipynb                               — Jupyter Notebook
3. S224008466_README.txt                          — This file
4. S224008466_demo_video.mp4                      — Video presentation

HOW TO RUN THE CODE
----------------------------------------------------------------
1. Open S224008466.ipynb in Jupyter Notebook or JupyterLab
2. Run cells in order from Cell 1 to Cell 18
3. Do NOT skip cells — each cell depends on the previous one

REQUIRED LIBRARIES
----------------------------------------------------------------
The following Python libraries must be installed before running:

  pip install numpy
  pip install matplotlib
  pip install networkx

All other modules used (heapq, math, random) are part of
Python's standard library and do not need to be installed.

Python version used: Python 3.x (recommended 3.8 or above)

LIBRARY DOWNLOAD LINKS
================================================================

NumPy
  Install : pip install numpy 
  Website : https://numpy.org
  Docs    : https://numpy.org/doc 

Matplotlib
  Install : pip install matplotlib
  Website : https://matplotlib.org
  Docs    : https://matplotlib.org/stable/index.html

NetworkX
  Install : pip install networkx
  Website : https://networkx.org
  Docs    : https://networkx.org/documentation/stable

CELL DESCRIPTIONS
================================================================

--- TASK 1: Baseline A* Planner with Constant Speed ---

Cell 1  (markdown) : Task 1 heading and description

Cell 2  (code)     : Import libraries
                     heapq, math

Cell 3  (code)     : Graph definition
                     21 nodes, 35 edges
                     Each edge: (neighbour, distance_km, bumpiness)
                     Fitzroy/Collingwood Melbourne street network
                     Note: Edge N16-N20 permanently removed
                     (road width 2.8m below 3.5m minimum)
                     Edge N4-N12 added (Hoddle St connection)

Cell 4  (code)     : Node coordinates and heuristic
                     Grid-based coordinates for 21 nodes
                     euclidean_heuristic(node, goal)
                     h(n) = euclidean_distance / 100
                     Admissible: never overestimates true cost

Cell 5  (code)     : A* baseline search function
                     astar_baseline(graph, start, goal,
                                    heuristic, speed=100)
                     Constant speed 100 km/h on all edges
                     Returns: path, cost, trace, expanded, generated

Cell 6  (code)     : Run baseline A* from N1 to N21
                     Prints full search trace: g(n), h(n), f(n)
                     Prints result: path, segment distances, total time

--- TASK 2: Fuzzy Inference System Design ---

Cell 7  (markdown) : Task 2 heading and description

Cell 8  (code)     : Fuzzy membership functions
                     Universes of discourse:
                       Bumpiness : 0-10
                       Fragility : 0-10
                       Speed     : 40-100 km/h
                     Helper functions: trimf(), trapmf()
                     Bumpiness MFs: smooth, moderate, rough
                     Fragility MFs: robust, sensitive, fragile
                     Speed MFs    : low, medium, high

Cell 9  (code)     : Fuzzy rule base
                     9 rules covering all input combinations
                     3 bumpiness x 3 fragility levels
                     Prints complete rule table

Cell 10 (code)     : Fuzzy inference engine
                     fuzzy_inference(bumpiness_val, fragility_val)
                     Step 1: Fuzzification
                     Step 2: Rule activation (AND = minimum)
                     Step 3: Aggregation (OR = maximum)
                     Step 4: Defuzzification (centroid method)
                     Output: crisp safe speed (40-100 km/h)

Cell 11 (code)     : Edge speed mapping
                     bumpiness_crisp: smooth=1.5, moderate=5.0,
                                      rough=8.5
                     get_edge_safe_speed(node_a, node_b,
                                         fragility_val)
                     Prints all 35 edge speeds for fragility=5.0

--- TASK 3: Integrated System, Replanning, Evaluation ---

Cell 12 (markdown) : Task 3 heading and description

Cell 13 (code)     : A* with fuzzy-informed speeds
                     astar_fuzzy(graph, start, goal,
                                 heuristic, fragility_val)
                     Replaces constant 100 km/h with
                     fuzzy safe speed per edge
                     Heuristic remains admissible (max speed=100)

Cell 14 (code)     : Proof 1 — edge cost comparison
                     Baseline vs fuzzy costs along optimal path
                     Shows why fuzzy system avoids rough edges

Cell 15 (code)     : Proof 2 — admissibility verification
                     h(n) vs true remaining cost for each node
                     Confirms h(n) never overestimates

Cell 16 (code)     : Run fuzzy A* across fragility levels
                     Tests: robust (1.5), sensitive (5.0),
                            fragile (8.5)
                     Comparison table vs baseline

Cell 17 (code)     : Replanning function
                     replan_school_zone(graph, original_path,
                       fragility_val, heuristic,
                       speed_cap=40, seed=42)
                     Trigger: 20% of route traversed
                     Constraint: 60% of edges capped at 40 km/h
                     Seed=42 ensures reproducibility

Cell 18 (code)     : Run replanning across all fragility levels
                     Prints before vs after comparison:
                     route, distance, time, nodes expanded

--- VISUALISATIONS ---

Cell 19 (markdown) : Visualisations heading

Cell 20 (code)     : Membership function plots
                     3 subplots: bumpiness, fragility, speed
                     Saved as: membership_functions.png

Cell 21 (code)     : Rule matrix heatmap
                     3x3 grid: bumpiness vs fragility
                     Colour coded: green=high, red=low
                     Saved as: rule_matrix.png

Cell 22 (code)     : Defuzzification plot
                     Representative segment: bumpiness=5.0,
                     fragility=5.0 (N6 to N10, moderate)
                     Shows 4 subplots: low, medium, high clipped,
                     aggregated surface with centroid output
                     Saved as: defuzzification.png

Cell 23 (code)     : Comparison bar chart
                     Travel time and distance:
                     baseline vs 3 fragility levels
                     Saved as: comparison_chart.png

Cell 24 (code)     : Agent-environment loop flowchart
                     Shows full hybrid system interaction:
                     DeliveryAgent, FuzzySystem, AStarPlanner,
                     ReactiveLayer, Environment
                     Class and method names match code
                     Saved as: flowchart.png

Cell 25 (code)     : Road network graph
                     21 nodes, 35 edges
                     Colour coded by bumpiness
                     Shows start (N1), goal (N21), school zone (N16)
                     Saved as: graph_network.png

Cell 26 (markdown) : End of notebook

KEY DESIGN DECISIONS
================================================================

1. GRAPH
   - Based on Fitzroy/Collingwood Melbourne street network
     originally developed in Assignment 1
   - 21 nodes, 35 edges after constraint adjustments
   - Edge N16-N20 removed: road width 2.8m < 3.5m minimum
   - Edge N4-N12 added: Hoddle St connection to meet
     35-edge requirement

2. HEURISTIC
   - h(n) = euclidean_distance(n, goal) / 100
   - Admissible: straight-line distance / max possible speed
   - Consistent: satisfies triangle inequality
   - Remains admissible in integrated system because
     100 km/h is the maximum fuzzy output speed

3. FUZZY SYSTEM
   - Mamdani inference method
   - AND operator: minimum
   - OR operator: maximum
   - Defuzzification: centroid method
   - Output clipped to 40-100 km/h

4. REPLANNING
   - Trigger: after 20% of route (rounded up to nearest node)
   - Constrained edges: 60% of all state-space edges
   - Selection method: random.seed(42) for reproducibility
   - Constrained speed: 40 km/h (school zone cap)
   - Unconstrained speed: fuzzy safe speed


EXPECTED OUTPUTS WHEN ALL CELLS RUN
================================================================

Cell 6  : A* search trace table + path N1->N5->N9->N13->
          N17->N18->N21, total 6.9 km, 4.14 mins

Cell 9  : Fuzzy rule table (9 rules printed)

Cell 11 : Edge speed table (35 edges, fragility=5.0)
          smooth=89.78 km/h, moderate=70.00 km/h,
          rough=51.68 km/h

Cell 16 : Comparison table baseline vs robust/sensitive/fragile

Cell 18 : Replanning results for all 3 fragility levels

Cells 20-25 : 6 plots saved as .png files in working directory

NOTES
================================================================

- All .png files are saved automatically when plots cells run
- If a plot window does not appear, check that matplotlib
  backend is set correctly for your environment
- The graph is undirected — all edges are bidirectional
- School zone replanning always uses seed=42 so results
  are identical across all runs

END OF README

