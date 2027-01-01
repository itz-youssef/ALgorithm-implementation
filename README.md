# Algorithm Implementations | C++ Data Structures

A team coursework repository implementing core search algorithms, heap-based data structures and alternative Fibonacci strategies with the C++ standard library.

## What it implements

- Iterative and recursive sequential and binary search (binary search requires sorted input).
- Recursive and dynamic-programming Fibonacci.
- Heap operations, a priority queue and heap-based sorting examples.

## Source layout

- [`Searching_methods.cpp`](Searching_methods.cpp) — Search algorithms and interactive menu.
- [`20230519.cpp`](20230519.cpp) — Fibonacci implementations.
- [`20220535.cpp`](20220535.cpp) — Heap and priority queue implementation.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "Searching_methods.cpp" -o search
./search
```

The other `.cpp` examples contain separate entry points and should be compiled individually.

## Scope and limitations

Educational implementations rather than a benchmarked library.

**Team:** Youssef Yasser Elsayed, Seif Eldeen Hassan and Jihad Shaban.
