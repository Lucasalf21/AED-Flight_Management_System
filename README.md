# Flight Management System

A C++ console application for exploring a flight network as a directed graph. Airports are vertices and airline-labelled routes are edges. Developed for the Algorithms and Data Structures (AED) course, 2023–2024.

## Key features

- **Fewest-flight routing:** breadth-first search finds routes based on the number of flights, with options to specify an airport, city, geographic coordinates or mixed endpoint types.
- **Airline filters:** restrict searches to selected carriers. Geographic searches use Haversine distances to identify the nearest airport.
- **Network statistics:** inspect connected destinations, reachable cities and countries within a layover limit, maximum trips measured in graph hops, and airport traffic rankings based on edge counts.
- **Connectivity analysis:** explores essential airports through DFS-based articulation-point detection on an undirected view of the network.

The supplied CSV dataset includes 3,019 airport records, 444 airline records and 63,832 flight-route records.

## Build and run

Requires a C++17 compiler and CMake 3.26 or newer.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
./AED2324_proj2
```

Launch from the build directory so the program can find the [airport, airline and route CSVs](files/) in `../files/`. Choose **Find the best flight option** to search by origin and destination, **Search with filters** to specify allowed airlines, or **Statistics** to explore the network.

## Implementation

- [CSV ingestion](src/Filereader.cpp) and [graph loading](src/GraphLoader.cpp)
- [BFS and graph analysis](src/Graph.cpp)
- [Route queries and statistics](src/Menu.cpp)
- [Generated Doxygen documentation](docs/html/index.html)

Source headers credit Lucas Alfonsi and Gonçalo Carvalho among the contributors. This is an academic graph-analysis tool using a static dataset, not a live flight booking service. Routes optimise flight count, not price or travel time; the implementation is not verified to enumerate every equal-length route. No automated tests are included, and the build/run instructions have not been rerun during this documentation review.
