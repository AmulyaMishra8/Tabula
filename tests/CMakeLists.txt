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