## Elevator Pitch
Security without performance overhead. 
Apply mitigations only where the bugs are. 
The bugs in the unpopular path.

For more:
[Paper](https://www.usenix.org/system/files/conference/atc17/atc17-li_yiwen.pdf) 
that details and confirms the insight


## Profiling

This repository currently contains code for getting a popular path profile.
The profile themselves are also available in this repository. We have also
made available the steps to run a kernel compiled with this profile 
over linuxkit.

We use linuxkit to run an nginx container and get it's profile of what
paths were run, using gcov. This path is in the granularity of functions.
This is at the granularity that [clang CFI](https://releases.llvm.org/10.0.0/tools/clang/docs/ControlFlowIntegrity.html) currently implements.

This profile is then fed back to the compiler while compiling the kernel
so the production kernel has selective CFI.

## Mitigations under Consideration
- Clang CFI 
    - currently being worked on
- Kernel CFI
    - fairly recent [kernel adaptation](https://lwn.net/Articles/893164/) of CFI
- Shadow Call Stack 
    - Deemed [too expensive/buggy](https://www.phoronix.com/news/LLVM-Drops-ShadowCallStack-x64) for x86_64 by the clang developers
- Stack Canaries
- KASAN/Bounds Checking

## Performance Benchmark
Benchmarks under consideration are:
- Apache Bench
- OSBench
- Phoronix Test Suite
- SPEC CPU
- PERF Benchmark
    - Initial results with PERF Benchmark show that selective CFI has 
    similar performance overhead (i.e. none) while full CFI has 3-10%
    overhead (breakdown and specifics to follow soon).

## Security Benchmark
The current security benchmarks are based on implementing CFI only. 

### Strategy: Exploit Adoption and execution

CVEs        | No CFI        | Partial CFI   | Full CFI      | Kernel Version 
------------|---------------|---------------|---------------|---------------
2021-8835   | Not Detected  | Detected      | Detected      | 5.4
2022-22555  | Not Detected  | Detected      | Detected      | 5.4
2022-0185   | Not Detected  | Not Detected  | Not Detected  | 5.15
2022-0847   | Not Detected  | Not Detected  | Not Detected  | 5.15

### Strategy: Pen and Paper Analysis

## Future Work
