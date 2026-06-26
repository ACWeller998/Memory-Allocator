cmake_minimum_required(VERSION 3.20)
project(MemoryAllocator VERSION 1.0 LANGUAGES CXX)

# Use C++20
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Export compile commands so clangd (IntelliSense) works
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# ---- Compiler Flags ----
add_compile_options(
    -Wall        # Enable common warnings
    -Wextra      # Enable extra warnings
    -Wpedantic   # Strict standard compliance
)

# ---- Core Library ----
# This is your allocator code, compiled as a library
# so both tests and benchmarks can link against it
add_library(allocator_lib
    src/arena.cpp
)

target_include_directories(allocator_lib PUBLIC include)

# ---- Fetch External Dependencies ----
include(FetchContent)

# Google Test
FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG        v1.15.2
)
FetchContent_MakeAvailable(googletest)

# Google Benchmark
FetchContent_Declare(
    googlebenchmark
    GIT_REPOSITORY https://github.com/google/benchmark.git
    GIT_TAG        v1.9.1
)
# Disable benchmark's own tests from building
set(BENCHMARK_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googlebenchmark)

# ---- Tests ----
add_executable(tests
    tests/test_arena.cpp
)
target_link_libraries(tests
    allocator_lib
    GTest::gtest_main
)

# ---- Benchmarks ----
add_executable(benchmarks
    benchmarks/bench_arena.cpp
)
target_link_libraries(benchmarks
    allocator_lib
    benchmark::benchmark
)