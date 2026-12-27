# TCP State Machine, Sequence Numbers, and Reassembler

## Overview
This experiment studies TCP connection states, sequence number handling, and out-of-order segment reassembly.

## Objectives
- Understand the TCP state machine.
- Examine TCP sequence numbers.
- Understand acknowledgment numbers.
- Implement or analyze TCP segment reassembly.
- Handle out-of-order data segments.

## Key Concepts
- **TCP State Machine:** Represents the different states of a TCP connection.
- **Sequence Number:** Identifies the position of data in a TCP stream.
- **Acknowledgment Number:** Indicates the next expected sequence number.
- **Out-of-Order Segment:** A segment received before an earlier segment.
- **Reassembly:** Combines received segments in the correct order.

## Procedure
1. Study TCP connection establishment and termination.
2. Examine sequence and acknowledgment numbers.
3. Create or execute the TCP reassembler.
4. Test normal segment arrival.
5. Test out-of-order segment arrival.
6. Test missing or duplicate segments if required.
7. Verify the reconstructed data.

## Expected Outcome
Understand how TCP maintains reliable and ordered communication using sequence numbers and segment reassembly.

## Requirements
- Ubuntu/Linux
- C Programming Language or the language specified by the lab
- GCC Compiler
- Networking tools
