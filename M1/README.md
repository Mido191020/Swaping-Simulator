# Milestone 1: FIFO

This folder contains a standalone FIFO page-replacement demonstration. It uses a 20-frame table and a queue of page numbers in arrival order. A hit does not change the queue; when all frames are occupied, the oldest resident page is evicted.

## Build and run

Run these commands from the repository root:

```sh
g++ -std=c++17 M1/main.cpp -o /tmp/fifo-simulator
/tmp/fifo-simulator
```

The program creates `input.txt` in the current directory, processes a fixed sequence that includes initial placements, hits, and eviction, then prints summary counts.

This is a fixed educational trace, not a configurable simulator or automated test suite.
