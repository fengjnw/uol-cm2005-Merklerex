# Merklerex Trading Simulator

A C++ console-based cryptocurrency trading simulation system developed as part of the UoL CM2005 Object Oriented Programming coursework.

## Description

Merklerex is a trading simulation that processes historical cryptocurrency market data and allows users to simulate trading strategies. The system reads CSV market data and provides an interactive interface for placing bids, asks, and managing a virtual wallet.

## Technologies Used

- **C++17** - Core programming language
- **CMake** - Build system
- **CSV Processing** - Historical market data analysis

## How to Build and Run

### Prerequisites
- CMake 3.10 or higher
- C++17 compatible compiler (GCC, Clang, or MSVC)

### Build Instructions
```bash
# Create build directory
mkdir build && cd build

# Configure the project
cmake ..

# Build the application
cmake --build .

# Run the executable
./merklerex
```

## Project Structure

```
├── CMakeLists.txt      # CMake configuration
└── src/
    ├── main.cpp            # Application entry point
    ├── MerkelMain.h/cpp    # Main application controller
    ├── OrderBook.h/cpp     # Order book management
    ├── OrderBookEntry.h/cpp # Individual order entries
    ├── CSVReader.h/cpp     # CSV file processing
    ├── Wallet.h/cpp        # Virtual wallet management
    ├── 20200317.csv        # Historical market data
    └── 20200601.csv        # Historical market data
```

## Features

- **Interactive Trading Interface**: Menu-driven console application
- **Order Book Management**: Process and manage buy/sell orders
- **Virtual Wallet**: Track virtual currency balances
- **Historical Data Processing**: Analyze real cryptocurrency market data
- **Market Statistics**: View market trends and statistics
- **Time-based Simulation**: Progress through historical time frames

## Usage

1. Launch the application
2. Choose from the menu options:
   - Print help
   - Print exchange stats
   - Make an offer (ask)
   - Make a bid
   - Print wallet status
   - Continue to next time frame

## Course Information

- **Course**: CM2005 Object Oriented Programming
- **Institution**: University of London
- **Academic Year**: 2024-2025

## Learning Objectives

- Object-oriented design principles
- File I/O and CSV processing
- Data structures and algorithms
- Financial market simulation
- C++ best practices

---
*This project was created as coursework for the University of London Computer Science degree program.*
