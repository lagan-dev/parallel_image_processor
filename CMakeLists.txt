cmake_minimum_required(VERSION 3.16)

project(ParallelImageProcessor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(BUILD_TESTS "Build the test suite" ON)
option(ENABLE_ASAN "Build the AddressSanitizer" OFF)
option(ENABLE_UBSAN "Build the Undefined Behavior Sanitizer" OFF)
option(ENABLE_TSAN "Build the Thread Sanitizer" OFF)

set(OPT_FLAGS -O3)

if(ENABLE_ASAN)
    add_compile_options(-fsanitize=address -g -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address)
    set(OPT_FLAGS -O1)
endif()

if(ENABLE_UBSAN)
    add_compile_options(-fsanitize=undefined -g -fno-omit-frame-pointer -fno-sanitize-recover=all)
    add_link_options(-fsanitize=undefined)
    set(OPT_FLAGS -O1)
endif()

if(ENABLE_TSAN)
    add_compile_options(-fsanitize=thread -g -fno-omit-frame-pointer)
    add_link_options(-fsanitize=thread)
    set(OPT_FLAGS -O1)
endif()

if(ENABLE_ASAN AND ENABLE_TSAN)
    message(FATAL_ERROR "ASan and TSan cannot be enabled together")
endif()

add_library(filters_lib src/filters.cpp src/image.cpp src/threadpool.cpp)
target_include_directories(filters_lib PUBLIC include)
target_compile_options(filters_lib PRIVATE -Wall -Werror -Wpedantic ${OPT_FLAGS})

add_executable(engine src/engine.cpp)
target_link_libraries(engine PRIVATE filters_lib)
target_compile_options(engine PRIVATE -Wall -Werror -Wpedantic ${OPT_FLAGS})

if(BUILD_TESTS)
    include(FetchContent)

    FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
        DOWNLOAD_EXTRACT_TIMESTAMP TRUE
    )
    FetchContent_MakeAvailable(googletest)

    enable_testing()
    add_subdirectory(test)
endif()
