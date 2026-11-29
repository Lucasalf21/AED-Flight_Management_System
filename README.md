# Flight Management System

A C++ route planner and analytics tool for an airline network. Airports are graph vertices, scheduled flights are directed edges, and each flight carries an airline code.

## Key Features

- **Fewest-stop routing** finds routes between airports and supports airline restrictions. You can select endpoints by airport, city, or geographic location.
- **Network statistics** show flights and reachable destinations, including destinations within a given number of stops.
- **Connectivity analysis** identifies essential airports by finding articulation points in the undirected view of the network. [Graph implementation](src/Graph.cpp)

## Run locally

Use CMake 3.26 or newer and a C++17 compiler.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
./AED2324_proj2
```

Launch from `build/` so the program can find the [airport, airline, and flight CSVs](files/) in `../files/`. Choose **Find the best flight option** for routing or **Statistics** to explore the network.
