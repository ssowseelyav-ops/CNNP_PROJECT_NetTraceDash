# Mathis Model and TLS

## Overview
This experiment predicts TCP throughput using the Mathis model and configures TLS communication. It compares theoretical throughput predictions with actual measured network performance.

## Objectives
- Understand the TCP Mathis model.
- Predict TCP throughput theoretically.
- Study the relationship between packet loss and throughput.
- Configure TLS communication.
- Understand secure communication using TLS.
- Compare theoretical and measured network performance.

## Key Concepts
- **Mathis Model:** A mathematical model used to estimate TCP throughput based on round-trip time and packet-loss probability.
- **TCP Throughput:** Amount of data successfully transmitted over a network per unit of time.
- **Packet Loss:** Occurs when transmitted packets fail to reach their destination.
- **RTT:** Round-Trip Time, the time taken for a packet to reach the destination and for its acknowledgment to return.
- **TLS (Transport Layer Security):** A security protocol that provides encryption and authentication for network communication.
- **Throughput Prediction:** Estimating network performance using mathematical calculations.

## Procedure
1. Set up the TCP client-server environment.
2. Collect RTT and packet-loss measurements.
3. Apply the Mathis model to predict TCP throughput.
4. Configure TLS communication between client and server.
5. Establish a secure connection.
6. Measure actual TCP throughput.
7. Compare theoretical predictions with measured results.
8. Analyze the differences between predicted and actual performance.

## Results to Record
- RTT measurements.
- Packet-loss probability.
- Theoretical TCP throughput.
- Actual measured throughput.
- TLS connection results.
- Comparison between theoretical and measured performance.

## Expected Outcome
Understand how the Mathis model predicts TCP throughput and how TLS provides secure network communication. Analyze the differences between theoretical predictions and actual network performance.

## Requirements
- Ubuntu/Linux
- GCC Compiler
- C Programming Language
- OpenSSL
- Networking tools
- TCP client-server environment
