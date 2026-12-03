# Milestone 2: Random Replacement

This standalone program simulates random frame replacement over a 20-frame table. It uses a Park–Miller-style linear congruential generator for selection and creates a 1,000-reference trace with hot and cold page ranges.

## Build and run

From the repository root:

```sh
g++ -std=c++17 M2Random-Replacement/main.cpp -o /tmp/random-simulator
/tmp/random-simulator
```

The program writes its generated trace to `input.txt`, prints the first 30 simulated references and final counters, and uses a time-based seed. Results are therefore not deterministic across runs.

This is a learning example. Its RNG and page-reference generation are not intended for security or performance benchmarking.
