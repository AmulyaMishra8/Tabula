# Project Setup Notes — Relational Database Engine (C++20 / CMake)

These are my learning notes from setting up the project skeleton: what I created,
where it lives, and *why*. Written as a reference for future me.

Toolchain confirmed at the start:

| Tool  | Version                     | Role                                  |
|-------|-----------------------------|---------------------------------------|
| CMake | 4.3.3                       | Build-system generator                |
| g++   | 16.1.0 (MinGW-w64, UCRT)    | C++ compiler (full C++20 support)     |
| Ninja | 1.13.2                      | Build tool (the "generator" CMake targets) |
| Git   | 2.54                        | Version control                       |

No MSVC (`cl`) installed → we build with **MinGW g++** + the **Ninja** generator.

---

## The big picture

- **CMake is a build-system *generator*** — it does not compile anything itself.
  It reads `CMakeLists.txt` files (portable, compiler-agnostic) and generates the
  real build files (Ninja files, in our case) that drive the compiler.
- It is **two-phase**:
  1. **Configure / generate** — CMake reads `CMakeLists.txt`, probes the compiler,
     downloads dependencies, and writes Ninja build files into `build/`.
  2. **Build** — Ninja actually compiles the code.
  You configure once; you can build many times without re-configuring (until you
  change a `CMakeLists.txt`).
- **Is CMake like Docker?** Partly. Both are *declarative recipes* with dependency
  tracking/caching. But they operate at different layers:
  - CMake = compiles source code into binaries. Output = your program.
  - Docker = packages an environment into an image. Output = a shipping container.
  They're complementary — a project can use CMake to build, then Docker to package
  the built binary. CMake is also two-phase (generate then build); Docker is more
  one-phase.

---

## Architecture goal

Three cleanly separated layers, so the storage engine knows nothing about SQL:

- **storage** — page/buffer/allocation concerns (empty for now)
- **model** — the in-memory data model: Value, Column, Row, Table, Database (built first)
- **api** — future network/query interface (placeholder)

Layers depend only *downward*. This is enforced mechanically by CMake: because the
`model` library never links `storage` or `api`, model's code physically cannot see
them. **The CMake dependency graph *is* the layering rule.**

---

## Step 1 — Directory skeleton

Created:

```
database/
├── include/          <- PUBLIC headers (the "what" — each layer's interface)
│   ├── storage/
│   ├── model/
│   └── api/
├── src/              <- IMPLEMENTATION (the "how") — .cpp files + main.cpp
│   ├── storage/
│   ├── model/
│   └── api/
└── tests/            <- test files (kept out of shipping code)
```

Command used (PowerShell):
```powershell
New-Item -ItemType Directory -Path include\storage, include\model, include\api, src\storage, src\model, src\api, tests
```

**Why this shape:**
- `include/` vs `src/` split = separate *what* (declarations) from *how* (definitions).
  Lets consumers depend on the interface without seeing/recompiling the implementation,
  and gives CMake one clean folder to expose as the include path.
- Layer subfolders mirrored under both trees → a file's header and source live at
  parallel paths (`include/model/table.hpp` ↔ `src/model/table.cpp`).
- Namespacing includes by layer (`include/model/...`) makes `#include "model/table.hpp"`
  self-documenting and collision-proof.
- `tests/` is a top-level sibling of `src/` because tests aren't part of the shipped product.

---

## Step 2 — Model headers (stubs)

Created `include/model/{value,column,row,table,database}.hpp`, each:

```cpp
#pragma once

class Value {   // (Column / Row / Table / Database)
};
```

**Why:**
- Model layer built first because it has **no dependencies** (storage/api will later
  depend on it, not vice versa).
- One class per header/source pair = default C++ organization; small files, easy to
  locate, minimal recompilation.
- The five types in dependency order (smallest → largest):
  - `Value`   — a single typed cell (the atom)
  - `Column`  — a column's schema (name + type)
  - `Row`     — one record (ordered collection of Values)
  - `Table`   — Columns (schema) + Rows (data)
  - `Database`— named collection of Tables (top of the model)
- **`#pragma once`** = include guard. A header can be `#include`d more than once per
  translation unit (e.g. table.hpp and row.hpp both pull in value.hpp); without a guard
  the class would be defined twice → error. Same job as `#ifndef/#define/#endif`, one line.
- Class body must end with `};` — the **semicolon is mandatory** (a class declaration is
  a statement). Forgetting it is a classic beginner error.
- Convention: class names PascalCase, filenames lowercase.

---

## Step 3 — Model sources (stubs)

Created `src/model/{value,column,row,table,database}.cpp`, each one line:

```cpp
#include "model/value.hpp"
```

**Why:**
- The **header/source pair is the fundamental unit of C++ compilation**: header
  *declares*, source *defines*. Nothing to define yet, but the pair + build wiring is
  ready for when methods get written.
- Each `.cpp` is a **translation unit** — compiled independently into an object file,
  then linked. Headers are NOT compiled alone; they ride along inside whatever `.cpp`
  includes them. A class with no `.cpp` never gets its implementation compiled.
- **Include your own header first** = discipline that (1) connects definitions to
  declarations and (2) proves the header is self-contained (compiles without needing
  something included ahead of it).
- Quotes `"..."` for your own headers; angle brackets `<...>` for system/library headers.

### KEY INSIGHT — how `#include "model/value.hpp"` resolves

Doubt I had: from `src/model/value.cpp`, how does it find `include/model/value.hpp`
and not `src/model/value.hpp`?

Answer: **there is no automatic rule that `src/` is a root.** For a *quoted* include the
compiler searches in this order:

1. **Directory of the including file** (`src/model/`). It joins that with the include text:
   `src/model/` + `model/value.hpp` = `src/model/model/value.hpp` — a nested `model/model/`
   that **doesn't exist**. (Note: it is NOT looking for `src/model/value.hpp`, because the
   include text is `model/value.hpp`, not `value.hpp`.) → not found, move on.
2. **Configured include search paths** (the `-I` dirs). CMake adds `include/` as one
   (Step 7). `include/` + `model/value.hpp` = `include/model/value.hpp` → **found.**

So two reasons there's no ambiguity: (a) there's no `value.hpp` under `src/` at all, and
(b) the `model/` prefix means the lookup never even asks about `src/model/value.hpp`.

Nuance: `<angle brackets>` **skip step 1** and only search configured paths — that's why
the convention is angle brackets for library headers.

---

## Step 4 — App entry point (`src/main.cpp`)

```cpp
int main() {
}
```

**Why:**
- Lives in `src/` root, NOT in a layer folder. Layer folders hold *library* code;
  `main.cpp` is the executable **entry point** — the spot the OS hands control to. It
  sits *above* the layers and will eventually wire them together.
- This separation lets tests link the same library code without pulling in a second
  `main()` (GoogleTest brings its own).
- `main` is special: exactly one per program. Returns `int` = **exit code** (0 = success,
  non-zero = failure; PowerShell reads it as `$LASTEXITCODE`). `main` alone may omit
  `return` — the compiler implies `return 0;`. An empty body is a valid, successful program.

---

## Step 5 — Placeholder test (`tests/placeholder_test.cpp`)

```cpp
#include <gtest/gtest.h>

TEST(PlaceholderTest, ItCompilesAndRuns) {
    EXPECT_EQ(1 + 1, 2);
}
```

**Why:**
- Tests the **plumbing**, not the model (model does nothing yet). Proves the whole test
  pipeline works: CMake fetches GoogleTest → compiles a test → links → a runner executes
  it and reports. Later, real tests only add logic; the harness is known-good.
- `#include <gtest/gtest.h>` — angle brackets: GoogleTest is an external library.
- `TEST(Suite, Name) { ... }` — macro that expands to a function AND **auto-registers** it,
  so the runner discovers it without a manual list.
- `EXPECT_EQ(a, b)` — asserts equality; `EXPECT_*` records failure and continues,
  `ASSERT_*` aborts the current test. `1+1==2` is deliberately trivial.
- **No `main()`** — GoogleTest's `gtest_main` provides one that runs all registered tests.
  This is exactly why app `main.cpp` is kept separate (two `main`s wouldn't link).

---

## Step 6 — Top-level `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.20)

project(database
    VERSION 0.1.0
    DESCRIPTION "A relational database engine built from scratch"
    LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)   # added later for IntelliSense (Step 11)

enable_testing()

add_subdirectory(src)
add_subdirectory(tests)
```

Line by line:

- **`cmake_minimum_required(VERSION 3.20)`** — must be first line. Sets the oldest CMake
  version allowed AND sets **policy behavior** to match that version (predictable, modern
  behavior instead of legacy quirks). 3.20 is a chosen *floor*, not my exact version.
- **`project(database VERSION ... DESCRIPTION ... LANGUAGES CXX)`** — must come right
  after. Probes the system for a compiler and populates many variables.
  - `LANGUAGES CXX` = C++ only. Without it, CMake also looks for a C compiler I don't
    need (wasted time / possible error). This call is what makes the compiler known,
    so the `set()` compiler settings must come *after* it.
- **`set(CMAKE_CXX_STANDARD 20)`** — request C++20 (CMake picks the right flag, `-std=c++20`).
- **`set(CMAKE_CXX_STANDARD_REQUIRED ON)`** — make it a HARD requirement; without it CMake
  may silently fall back to an older standard.
- **`set(CMAKE_CXX_EXTENSIONS OFF)`** — plain `-std=c++20` not `-std=gnu++20`; keeps code
  standard-conforming and portable (no accidental GNU-only features).
- **`enable_testing()`** — activates CTest. Must be in the top-level file BEFORE
  `add_subdirectory(tests)` so the subdirectory can register tests into it.
- **`add_subdirectory(src)` / `add_subdirectory(tests)`** — descend into each folder and
  process its `CMakeLists.txt`. Order matters: `src` before `tests`, because tests link
  the libraries defined in `src`.

---

## Step 7 — `src/CMakeLists.txt` (targets)

```cmake
add_library(model
    model/value.cpp
    model/column.cpp
    model/row.cpp
    model/table.cpp
    model/database.cpp)

target_include_directories(model
    PUBLIC ${CMAKE_SOURCE_DIR}/include)

add_executable(database_app
    main.cpp)

target_link_libraries(database_app
    PRIVATE model)
```

**Core concept — a "target":** one thing you build (library or executable). Modern CMake
is *target-centric*: you attach sources, include dirs, and dependencies to targets, and
these properties can be **scoped** (which is how layer separation is enforced).

- **`add_library(model ...)`** — creates a **library** target from the five `.cpp` files
  (paths relative to `src/`). Only `.cpp` listed (headers ride along inside sources).
  This library *is* the model layer as a build artifact.
- **`target_include_directories(model PUBLIC ${CMAKE_SOURCE_DIR}/include)`** — THE line
  that makes `include/` a search root (the `-I include` promised in Step 3).
  `${CMAKE_SOURCE_DIR}` = absolute path to the top-level source dir.
  Scope keywords:
  - `PRIVATE`   — used to build this target only.
  - `INTERFACE` — not for this target, but passed to anything that links it.
  - `PUBLIC`    — both.
  Chose **PUBLIC** because model's own `.cpp`s need `include/`, AND app/tests that link
  model also need model's headers. PUBLIC = "I need it, and so does anyone who uses me."
  This propagation means app/tests get the include path automatically by linking model.
- **`add_executable(database_app main.cpp)`** — the runnable app (named `database_app`,
  not `database`, to avoid clashing with the project name).
- **`target_link_libraries(database_app PRIVATE model)`** — links model into the app AND
  inherits all of model's PUBLIC properties (so the app can `#include "model/..."` for
  free). `PRIVATE` because an executable has no dependents to propagate to.

**Empty layers later:** when storage/api get code, add `add_library(storage ...)` etc.
here. NEVER link storage/api into model — that *absence* is what enforces the architecture.

---

## Step 8 — `tests/CMakeLists.txt` (GoogleTest)

```cmake
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.17.0)

FetchContent_MakeAvailable(googletest)

add_executable(model_tests
    placeholder_test.cpp)

target_link_libraries(model_tests
    PRIVATE model gtest_main)

include(GoogleTest)
gtest_discover_tests(model_tests)
```

**Concept — FetchContent:** built-in CMake module that **downloads a dependency's source
at configure time and builds it as part of your project.** (Alternative `find_package`
expects it pre-installed.) Version is pinned → reproducible, self-contained; costs a
one-time download on first configure.

- **`include(FetchContent)`** — loads the FetchContent module's commands. (CMake's
  `include()` loads CMake code, NOT C++ headers — same word, different world.)
- **`FetchContent_Declare(googletest GIT_REPOSITORY ... GIT_TAG ...)`** — describes the
  dependency; doesn't download yet. `GIT_TAG v1.17.0` pins an exact release for
  reproducibility (verify the tag against github.com/google/googletest/releases).
- **`FetchContent_MakeAvailable(googletest)`** — actually downloads + adds GoogleTest's
  build. Creates targets: `gtest` (core), `gtest_main` (core + a ready `main()`), `gmock`.
  Downloads into `build/` (not the source tree), so `.gitignore` keeps it out of git.
- **`add_executable(model_tests placeholder_test.cpp)`** — the test-runner executable.
- **`target_link_libraries(model_tests PRIVATE model gtest_main)`** — links:
  - `gtest_main` → framework + the pre-written `main()` (transitively pulls in `gtest`).
    This is why the test file had no `main()`.
  - `model` → my library. Placeholder doesn't use it yet, but linking now means real
    tests compile with no further CMake changes; also gets `include/` for free (PUBLIC).
  - `PRIVATE` because it's a final executable.
- **`include(GoogleTest)`** — loads the `GoogleTest` module (different from FetchContent),
  which provides `gtest_discover_tests`.
- **`gtest_discover_tests(model_tests)`** — after building, RUNS the exe to enumerate its
  tests and registers each with CTest individually (so `ctest` lists them one by one).
  Needs `enable_testing()` from Step 6.

---

## Step 9 — Repo hygiene

### `.gitignore`
```gitignore
# Build directory (all generated output, including fetched GoogleTest)
build/
out/

# CMake bookkeeping (in case of an accidental in-source configure)
CMakeCache.txt
CMakeFiles/
cmake_install.cmake
CTestTestfile.cmake

# Editor / IDE
.vscode/
.idea/

# OS junk
Thumbs.db
.DS_Store
```
Golden rule: **commit source, never generated artifacts.** `build/` catches the bulk
(object files, binaries, CMake cache, downloaded GoogleTest) because we do an
**out-of-source build**. The CMake lines are a safety net for accidental in-source builds.

### `README.md`
Front page: project name (single top-level `#` H1), architecture, layout, build commands.
Learned: a README should open with one H1 that is the project name.

### `git init`
Turns the folder into a git repo (creates hidden `.git/`). Done at the *end* of setup so
the first `git status` is clean (only real source files, no build noise). First commit
deferred until the build was proven green.

---

## Step 10 — Configure, build, run

**Gotcha hit:** first `cmake -S . -B build` failed with
`Building for: NMake Makefiles` / `'nmake' ... no such file or directory` /
`CMAKE_CXX_COMPILER not set`.

**Why:** the **generator** = the build tool CMake generates files for (Ninja, Make, NMake,
Visual Studio...). On Windows with no toolchain specified, CMake defaulted to **NMake
Makefiles**, which needs `nmake` (ships with MSVC) — not installed. It was also hunting
for MSVC's compiler. I have Ninja + g++ instead.

**Fix:**
```powershell
Remove-Item -Recurse -Force build     # bad generator is baked into the cache; clear it
cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
```
- `-G Ninja` = choose the **G**enerator.
- `-D VAR=value` = define a CMake variable from the command line (`-DCMAKE_CXX_COMPILER=g++`
  pins the compiler so CMake stops looking for MSVC).
- The generator + compilers are then remembered in the cache, so later configures are just
  `cmake -S . -B build` (no flags).

**Then:**
```powershell
cmake --build build          # phase 2: Ninja compiles model, app, GoogleTest, tests
ctest --test-dir build       # runs the registered tests
```

Result:
```
100% tests passed, 0 tests failed out of 1
```
That green line proves the ENTIRE pipeline works: CMake configure → g++ compile →
link → GoogleTest → CTest run. Milestone complete.

**Editor vs compiler distinction (important):** a VS Code message
"*#include errors detected... Squiggles are disabled*" is **IntelliSense**, NOT the
compiler. The real build (g++ via Ninja) gets its include paths from CMake; IntelliSense
uses its own config and hadn't been told where GoogleTest lives. Editor squiggles ≠
compiler errors. Source of truth = the terminal output of `cmake --build build` / `ctest`.

---

## Step 11 — Clear the squiggle (IntelliSense)

1. Added to top-level `CMakeLists.txt`:
   ```cmake
   set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
   ```
   → makes CMake emit `build/compile_commands.json`, a **compilation database**: a JSON
   list of every source file + the exact compile command used (all `-I` paths and flags).
   Tools read it to understand code the same way the compiler does. (Works with Ninja/Make
   generators.)
2. Reconfigured: `cmake -S . -B build` (no flags — cache remembers).
3. Pointed the C/C++ extension at it via `.vscode/c_cpp_properties.json`:
   ```json
   {
       "version": 4,
       "configurations": [
           {
               "name": "MinGW-g++",
               "compileCommands": "${workspaceFolder}/build/compile_commands.json",
               "compilerPath": ".../mingw64/bin/g++.exe",
               "cStandard": "c17",
               "cppStandard": "c++20",
               "intelliSenseMode": "windows-gcc-x64"
           }
       ]
   }
   ```
   `.vscode/` is already gitignored, so it won't clutter the repo.
   (Alternative: install the "CMake Tools" extension for automatic IntelliSense.)

---

## Quick command reference

```powershell
# First configure (this machine: MinGW + Ninja)
cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++

# Later configures (cache remembers generator + compiler)
cmake -S . -B build

# Build
cmake --build build

# Run tests
ctest --test-dir build
```

## Next milestone
Fill in the model layer: give `Value`, `Column`, `Row`, `Table`, `Database` real members
and methods, and write real GoogleTest cases against them (they already link `model`).
