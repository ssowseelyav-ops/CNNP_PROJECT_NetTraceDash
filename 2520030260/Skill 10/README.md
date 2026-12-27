# RTO Estimation and Loss Recovery

## Overview
This experiment studies TCP Retransmission Timeout (RTO) estimation, implements loss-recovery mechanisms, and validates TCP behaviour under packet-loss conditions.

## Objectives
- Understand TCP retransmission.
- Study Round-Trip Time (RTT).
- Estimate Retransmission Timeout (RTO).
- Analyze packet-loss recovery.
- Validate TCP behaviour under network failures.

## Key Concepts
- **RTT:** Time taken for a packet to reach the destination and for its acknowledgment to return.
- **RTO:** Timeout after which TCP may retransmit unacknowledged data.
- **Retransmission:** Sending data again when delivery is not confirmed.
- **Packet Loss:** Situation where transmitted packets fail to reach their destination.
- **Loss Recovery:** Mechanisms used by TCP to recover from packet loss.

## Procedure
1. Study TCP retransmission mechanisms.
2. Collect RTT measurements.
3. Calculate or examine RTO values.
4. Run TCP communication under normal conditions.
5. Introduce packet loss using the lab test environment.
6. Observe retransmissions and acknowledgments.
7. Compare normal and packet-loss results.

## Expected Outcome
Understand how TCP estimates retransmission timeouts and maintains reliable communication under packet-loss conditions.

## Requirements
- Ubuntu/Linux
- C Programming Language or the language specified by the lab
- GCC Compiler
- Networking tools
