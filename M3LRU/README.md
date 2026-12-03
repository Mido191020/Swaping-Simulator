# Milestone 3: LRU

This standalone program simulates least-recently-used replacement with 20 frames. A logical clock records the most recent access time for each resident page; when memory is full, the valid frame with the oldest timestamp is replaced.

## Build and run

From the repository root:

```sh
g++ -std=c++17 M3LRU/main.cpp -o /tmp/lru-simulator
/tmp/lru-simulator
```

The program generates a 1,000-reference trace in `input.txt`, prints the first 30 references and frame states, and writes the full trace and frame states to `visualizer_log.txt`. The generated workload is time-seeded, so exact statistics vary.

This is an educational simulator and does not model disk I/O or real system performance.
