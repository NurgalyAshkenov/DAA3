City Transportation MST (Assignment 3)

Student: Nurgaly Ashkenov

Group: SE-2406

Course instructor: Nursultan Khaimuldin

This is a small student project where I compare Prim's vs Kruskal's algorithms on a city road network (minimum spanning tree). It's implemented in clean Java with Maven, and a couple of datasets are used to test performance and correctness.

Quick Start (in INTELLIJ)

Open the project in IntelliJ IDEA.

Go to Run → Edit Configurations... → + → Application:

Main class: edu.aitu.daa.mst.MainApp

Program arguments:

run -in src/main/resources/datasets/assign_3_input.json -out out/output.json -csv out/summary.csv


JRE: Java 17 (Temurin or JetBrains runtime 17)

Press the green run button (or Shift+F10).

Results will appear in the out/ directory:

out/output.json — Detailed results per graph for both algorithms

out/summary.csv — Compact table with total cost, time, and operations

Note: Every run overwrites these files. If you want to keep older results, change the output file names like -out out/output_v2.json -csv out/summary_v2.csv.

Quick Start (for jar)

If you prefer the terminal:

mvn -q -DskipTests package
java -jar target/city-mst-assignment-unique-1.0.0-shaded.jar run -in src/main/resources/datasets/assign_3_input.json -out out/output.json -csv out/summary.csv


For Windows, use backslashes (\) for paths. Make sure java -version shows 17.

Datasets

src/main/resources/datasets/assign_3_input.json — Main dataset with several graphs:

small (for debugging and correctness)

medium (timings start to differ a bit)

large (light stress, still fast)

disconnected (to check if we don't pretend there's an MST)

You can add your own graphs by appending to the graphs array. Graph IDs can be 1, 2, 3, etc., no need to overthink it.

JSON Format Reminder
{
"graphs": [
{
"id": 1,
"nodes": ["A", "B", "C", "D"],
"edges": [
{"from": "A", "to": "B", "weight": 3.0},
{"from": "B", "to": "C", "weight": 1.5},
{"from": "C", "to": "D", "weight": 2.0}
]
}
]
}


The graph is undirected.

Weights are non-negative numbers (double).

Node labels are unique strings.

What The Program Writes

out/output.json (per input graph):

input_stats: Vertices and edges count

prim: Status, MST edges (labels), total cost, operations, time in ms

kruskal: Same structure

If the graph is disconnected, the status will be "DISCONNECTED", and there will be no MST edges.

out/summary.csv (two rows per graph):

graph_id,algo,total_cost,time_ms,operations
1,Prim,XX.XX,YY.YY,ZZZ
1,Kruskal,XX.XX,YY.YY,ZZZ
...


These outputs update each time the code runs.

Tests

To run tests:

mvn test


Checks include:

Same total MST cost for Prim and Kruskal on connected graphs

|MST| = V - 1

Non-negative time and operation counters

Disconnected graphs handled gracefully

How I Count Operations

Kruskal: Increases a counter on each comparison during sorting and union/find steps.

Prim: Increments a counter on relaxation attempts from the current vertex.

This isn't a lab-grade benchmark (JVM warm-up is a thing), but it's consistent enough within one run to compare tendencies.

Tiny Theory To Practice

Kruskal usually performs better on sparse graphs (lots of vertices, few edges). Sorting E log E plus fast union-find is efficient.

Prim works well on denser graphs with a good priority queue.

Real life depends on your graph shape.

Repo Map (Short)
src/main/java/edu/aitu/daa/mst/
Edge.java          // Tiny edge holder
Graph.java         // Labels, edges, adjacency
PrimSolver.java    // Heap-based Prim
KruskalSolver.java // Sort + union-find
UnionFind.java     // Rank + path compression
OpCounter.java     // Tiny counter
MstResult.java     // DTO for results
JsonIO.java        // Read/write JSON and CSV
MainApp.java       // CLI

src/test/java/...    // JUnit tests
src/main/resources/datasets/
assign_3_input.json   // Main dataset
docs/graphs/
graph_1.png, graph_2.png // Static examples (don't auto-update)

Common Oops And Quick Fixes

Unsupported class version (61 vs 52): You ran Java 8; install Java 17.

NoClassDefFoundError: com/google/gson: Run the shaded jar or run from IntelliJ app config (module classpath).

Run button gone: Go to View → Appearance → Toolbar, and check your run configuration exists.