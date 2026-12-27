# I/O Model Comparison and Memory Budget Analysis

## Overview
This experiment compares four server I/O models: Fork, Thread, Select, and Epoll. Their performance and memory consumption are analyzed under different client connection loads.

## Objectives
- Understand different server I/O models.
- Compare Fork, Thread, Select, and Epoll.
- Measure memory consumption.
- Analyze throughput under different connection loads.
- Evaluate performance and scalability.

## Key Concepts
- **Fork:** Creates separate processes to handle requests.
- **Thread:** Uses multiple threads for concurrent operations.
- **Select:** Monitors multiple file descriptors for readiness.
- **Epoll:** Efficiently monitors multiple file descriptors using event notifications.
- **Throughput:** Number of requests processed per second.
- **Memory Usage:** Amount of memory consumed by the application.

## Procedure
1. Open Ubuntu terminal using WSL.
2. Create the project directory.
3. Create the required Python files.
4. Check the syntax of all Python files.
5. Set the open-file limit.
6. Run a quick benchmark.
7. Execute full benchmark tests with different connection loads.
8. Calculate average performance.
9. Compare memory consumption and throughput.

## Performance Metrics
- Number of connections.
- Requests per second.
- Memory consumption.
- CPU usage.
- Latency.
- Failed connections.

## Expected Outcome
Understand the differences between Fork, Thread, Select, and Epoll and identify their performance and memory trade-offs.

## Requirements
- Ubuntu on WSL
- Python 3
- Visual Studio Code
- Windows Operating System
