cmake_minimum_required(VERSION 3.16)

project(ParallelImageProcessor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(BUILD_TESTS "Build the test suite" ON)
option(ENABLE_ASAN "Build with AddressSanitizer" OFF)
option(ENABLE_UBSAN "Build with UndefinedBehaviorSanitizer" OFF)
option(ENABLE_TSAN "Build with ThreadSanitizer" OFF)
option(ENABLE_SANITIZERS "Build with ASan and UBSan (legacy option)" OFF)

if(ENABLE_SANITIZERS)
    set(ENABLE_ASAN ON)
    set(ENABLE_UBSAN ON)
endif()

if(ENABLE_TSAN AND (ENABLE_ASAN OR ENABLE_UBSAN))
    message(FATAL_ERROR "ThreadSanitizer cannot be combined with ASan or UBSan")
endif()

set(SANITIZER_FLAGS)
if(ENABLE_ASAN)
    list(APPEND SANITIZER_FLAGS -fsanitize=address)
endif()
if(ENABLE_UBSAN)
    list(APPEND SANITIZER_FLAGS -fsanitize=undefined -fno-sanitize-recover=all)
endif()
if(ENABLE_TSAN)
    list(APPEND SANITIZER_FLAGS -fsanitize=thread)
endif()

if(SANITIZER_FLAGS)
    add_compile_options(${SANITIZER_FLAGS} -fno-omit-frame-pointer -g -O1)
    add_link_options(${SANITIZER_FLAGS})
    set(OPT_FLAGS -O1)
else()
    set(OPT_FLAGS -O3)
endif()

set(SOURCES
    src/image.cpp
    src/engine.cpp
    src/threadpool.cpp
)

add_library(filters_lib src/filters.cpp src/image.cpp src/threadpool.cpp)
target_include_directories(filters_lib PUBLIC include)
target_compile_options(filters_lib PRIVATE -Wall -Werror -Wpedantic ${OPT_FLAGS})

add_executable(engine ${SOURCES})
target_include_directories(engine PRIVATE include)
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
