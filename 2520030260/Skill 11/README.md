# Slow Start, AIMD Convergence, and Buffer Sizing

## Overview
This experiment analyzes TCP Slow Start and AIMD (Additive Increase Multiplicative Decrease) congestion control. It observes congestion-window convergence and evaluates how buffer sizing affects network performance.

## Objectives
- Understand TCP Slow Start.
- Study AIMD congestion control.
- Observe congestion-window growth.
- Analyze congestion-window convergence.
- Evaluate the effect of buffer sizes on TCP performance.

## Key Concepts
- **TCP Slow Start:** A congestion-control mechanism that gradually increases the congestion window during the initial phase of a TCP connection.
- **AIMD:** Additive Increase Multiplicative Decrease adjusts the congestion window based on network conditions.
- **Congestion Window (cwnd):** Controls the amount of unacknowledged data that can be transmitted.
- **Congestion Control:** Prevents excessive network traffic and congestion.
- **Buffer Sizing:** Determines how much data can be temporarily stored during transmission.

## Procedure
1. Set up the TCP client-server environment.
2. Establish a TCP connection.
3. Observe TCP Slow Start behaviour.
4. Monitor congestion-window growth.
5. Analyze AIMD congestion control.
6. Observe congestion-window changes under different network conditions.
7. Experiment with different buffer sizes.
8. Compare throughput and network performance.

## Results to Record
- Initial congestion-window value.
- Congestion-window growth.
- AIMD behaviour.
- Buffer sizes used.
- Throughput and latency measurements.
- Changes in performance under different buffer configurations.

## Expected Outcome
Understand how TCP Slow Start and AIMD control congestion and how buffer sizing influences throughput and network performance.

## Requirements
- Ubuntu/Linux
- GCC Compiler
- C Programming Language
- Networking tools
- TCP client-server environment
