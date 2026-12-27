# Level-Triggered and Edge-Triggered I/O, and Backpressure

## Overview
This experiment examines level-triggered and edge-triggered event handling, implements backpressure management, and identifies faults that may remain undetected during basic testing.

## Objectives
- Understand Level-Triggered I/O.
- Understand Edge-Triggered I/O.
- Compare event notification mechanisms.
- Implement backpressure management.
- Identify event-handling problems under load.

## Key Concepts
- **Level-Triggered (LT):** Reports readiness while a condition remains true.
- **Edge-Triggered (ET):** Reports readiness when the state changes.
- **Backpressure:** Controls incoming data when the system cannot process it efficiently.
- **Non-Blocking I/O:** Allows operations to return without waiting indefinitely.
- **Event Loop:** Monitors and processes I/O events.

## Procedure
1. Study the LT and ET event-handling mechanisms.
2. Implement or execute both I/O modes.
3. Generate input and observe event notifications.
4. Compare partial-read handling.
5. Introduce increased workload.
6. Implement backpressure.
7. Observe system behaviour and identify possible faults.

## Expected Outcome
Understand the differences between LT and ET and learn how backpressure helps manage system resources under heavy workloads.

## Requirements
- Ubuntu/Linux
- C Programming Language
- GCC Compiler
- Networking and I/O tools
