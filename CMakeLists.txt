cmake_minimum_required(VERSION 3.20)

project(tabula
    VERSION 0.1.0
    DESCRIPTION "A relational database engine built from scratch"
    LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Emit build/compile_commands.json so editors/IntelliSense know the real
# include paths and flags (clears bogus #include squiggles).
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

enable_testing()

add_subdirectory(src)
add_subdirectory(tests)
