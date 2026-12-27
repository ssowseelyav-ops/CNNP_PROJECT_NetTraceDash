# Socket Walkthrough, Backlog and HTTP Framing

## Overview
This experiment explores socket communication, connection backlogs, and HTTP message framing. It focuses on how clients and servers communicate and handle incoming connections.

## Objectives
- Understand client-server socket communication.
- Examine connection backlog behaviour.
- Understand TCP socket operations.
- Implement HTTP message framing.
- Investigate incomplete and incorrectly framed messages.

## Key Concepts
- **Socket:** An endpoint used for network communication.
- **Backlog:** Queue for pending connection requests.
- **HTTP Framing:** Identifying the beginning and ending of HTTP messages.
- **Content-Length:** Specifies the expected HTTP body size.
- **Partial Read:** Occurs when only part of the available data is received.

## Procedure
1. Create client and server programs.
2. Compile and execute the server.
3. Establish a client-server connection.
4. Exchange messages between client and server.
5. Observe connection backlog behaviour.
6. Test complete and incomplete HTTP messages.
7. Analyze framing errors.

## Expected Outcome
Understand socket communication, connection backlogs, and how HTTP messages are correctly framed over TCP.

## Requirements
- Ubuntu/Linux
- GCC Compiler
- C Programming Language
- Terminal
