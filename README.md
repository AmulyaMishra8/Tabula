# Tabula

A relational database engine built from scratch in C++20, as a long-term
learning project. (*tabula* — Latin for "tablet / table", the core relational unit.)

## Architecture

Three cleanly separated layers:

- **storage** — page/buffer/allocation concerns (not yet implemented)
- **model** — the in-memory data model: Value, Column, Row, Table, Database
- **api** — future network/query interface (placeholder)

The storage engine knows nothing about SQL; layers depend only downward.

## Layout

    include/    public headers, namespaced by layer
    src/        implementation (+ main.cpp, the app entry point)
    tests/      GoogleTest-based tests

## Building

    cmake -S . -B build
    cmake --build build
    ctest --test-dir build

Requires CMake 3.20+ and a C++20 compiler.