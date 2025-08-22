cmake_minimum_required(VERSION 3.10)

# Set the project name and version
project(merklerex VERSION 1.0)

# Specify the C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Add compiler flags for better debugging and warnings
set(CMAKE_CXX_FLAGS_DEBUG "-g -Wall -Wextra")
set(CMAKE_CXX_FLAGS_RELEASE "-O3 -DNDEBUG")

# Set default build type to Debug if not specified
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug)
endif()

# Include the src directory for headers
include_directories(src)

# Collect all source files
set(SOURCES
    src/main.cpp
    src/MerkelMain.cpp
    src/OrderBook.cpp
    src/OrderBookEntry.cpp
    src/CSVReader.cpp
    src/Wallet.cpp
)

# Create the executable
add_executable(merklerex ${SOURCES})

# Copy CSV data files to build directory
configure_file(${CMAKE_SOURCE_DIR}/src/20200317.csv ${CMAKE_BINARY_DIR}/20200317.csv COPYONLY)
configure_file(${CMAKE_SOURCE_DIR}/src/20200601.csv ${CMAKE_BINARY_DIR}/20200601.csv COPYONLY)

# Print build information
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ standard: ${CMAKE_CXX_STANDARD}")
