# Page-Replacement Simulator

A set of small C++ programs for exploring page replacement in a simulated memory with 20 frames. The root program demonstrates FIFO; separate milestone directories contain random-replacement and LRU examples.

## Build the root FIFO program

Requires CMake 3.27 or newer and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build
./build/Virtual_Memory_Replacement_Policy_Simulator
```

The root program generates `input.txt` in the current working directory, replays a fixed page-reference sequence, and prints hit, miss, and compulsory-miss counts.

## Run milestone programs

The milestone programs are separate source files and are not built by the root CMake target:

```sh
g++ -std=c++17 M1/main.cpp -o build/fifo
g++ -std=c++17 M2Random-Replacement/main.cpp -o build/random
g++ -std=c++17 M3LRU/main.cpp -o build/lru
```

Run each executable from the repository root. The random and LRU programs generate their own 1,000-reference trace in `input.txt`; the LRU program also writes `visualizer_log.txt`.

## Scope

These are educational simulations, not operating-system paging implementations. They model page identifiers and frame replacement in process memory; they do not perform disk I/O or measure real hardware performance. Random-policy results vary between runs.
