# DNS Resolution and Web Page Load Analysis

## Overview
This experiment studies DNS resolution, caching behaviour, and TTL values. It also analyzes how DNS lookup time affects webpage loading performance.

## Objectives
- Understand DNS resolution.
- Identify IP addresses associated with domain names.
- Examine DNS caching behaviour.
- Analyze DNS records and TTL values.
- Measure webpage loading time.

## Key Concepts
- **DNS:** Converts domain names into IP addresses.
- **DNS Record:** Contains information about a domain.
- **TTL:** Determines how long DNS information can be cached.
- **DNS Caching:** Stores previously resolved DNS information.
- **Webpage Loading Time:** Time required to establish a connection and load a webpage.

## Procedure
1. Install GCC, CURL, and DNS utilities.
2. Create the DNS analysis C program.
3. Compile and execute the program.
4. Observe DNS lookup timings.
5. Use the dig command to check DNS records and TTL.
6. Use CURL to measure webpage loading time.
7. Repeat the request and compare the results.

## Example Commands
```bash
dig example.com A +noall +answer
```

```bash
curl -o /dev/null -s -w "DNS lookup: %{time_namelookup}\nTotal time: %{time_total}\n" https://example.com
```

## Expected Outcome
Understand DNS resolution, caching behaviour, TTL values, and their impact on webpage loading time.

## Requirements
- Ubuntu/Linux
- GCC Compiler
- CURL
- DNS Utilities
