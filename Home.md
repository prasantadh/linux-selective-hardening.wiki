## Elevator Pitch
Security without performance overhead. 
Apply mitigations only where the bugs are. 
The bugs are in the unpopular path.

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
```txt
https://www.kernel.org/doc/Documentation/security/self-protection.txt 
is the kernel documentation on it’s security goals.
```
- Clang CFI / KCFI
    - for a while, CFI schemes provided for user space by LLVM-project 
was supported in the linux kernel 
but has now been adapted into the kernel as KCFI (K for kernel)
    - [LWN Article](https://lwn.net/Articles/893164/) discussing the KCFI patches
    - [Clang website](https://clang.llvm.org/docs/ControlFlowIntegrity.html) reports 
the overhead to be less than 1% which makes this mitigation unsuitable for us.
    - This repository provides some PoC samples to play with regardless.
- Shadow Call Stack 
    - Deemed [too expensive/buggy](https://www.phoronix.com/news/LLVM-Drops-ShadowCallStack-x64) 
for x86_64 by the clang developers
    - [SafeStack](https://clang.llvm.org/docs/SafeStack.html), a later alternative seems to provide
the same security guarantees but is not supported in the kernel currently. Even when supported,
the overhead is reported at less than 0.1% which makes this unsuitable for our purposes.
- KASAN/Bounds Checking

### Stack Canaries
- This article provides some details as to what different options on gcc are 
regarding the stack canaries and what design decisions are relevant for the kernel. 
The comments themselves are also enlightening: https://lwn.net/Articles/584225/
- This is another article on kernel integrating the stack canaries https://lwn.net/Articles/584278/
    - ubuntu has `-strong` option enabled by [default](https://wiki.ubuntu.com/ToolChain/CompilerFlags)
    - so does the linuxkit [default configuration](https://github.com/linuxkit/linuxkit/blob/master/kernel/config-5.15.x-x86_64)
```txt
      - defconfig
        11430641 kernel text size
        36110 function bodies

      - defconfig + CONFIG_CC_STACKPROTECTOR_REGULAR
        11468490 kernel text size (+0.33%)
        1015 of 36110 functions are stack-protected (2.81%)

      - defconfig + CONFIG_CC_STACKPROTECTOR_STRONG via this patch
        11692790 kernel text size (+2.24%)
        7401 of 36110 functions are stack-protected (20.5%)
```
- This details the gcc decisions on what the compiler supports for `-fstack-protector-strong` 
This is good for details on which functions are [instrumented](https://gcc.gnu.org/legacy-ml/gcc-patches/2012-06/msg00974.html)
- [The main article](ihttps://docs.google.com/document/d/1xXBH6rRZue4f296vGt9YQcuLVQHeE516stHwt8M9xyU/edit) 
making the case of `-fstack-protector-strong` 
- [This article](https://lwn.net/Articles/584278/) hints that the costs are non-trivial but doesn’t discuss how much
    - How are they computing how many functions have the stack canary enabled?
    - [canary overhead](https://www.usenix.org/legacy/publications/library/proceedings/sec98/full_papers/full_papers/cowan/cowan_html/node12.html)

    Increment | Standard Runtime | Canary Runtime | % Overhead
    ----------|------------------|----------------|-----------
    i++ | 15.1 | 15.1 | NA
    void inc() | 35.1 | 60.2 | 125%
    void inc(int \*) | 47.7 | 70.2 | 69%
    int inc(int) | 40.1 | 60.2 | 80%
    Table 2: Microbenchmark: Canary Function Call Overhead

    - CAVEAT: This is to be considered upper bound on canary overhead. The cost is constant at “7 instructions per function call” so for a more involved function, the % overhead will decrease.

- [This paper](https://dl.acm.org/doi/pdf/10.1145/2714576.2714635) reports the overhead anywhere between -2.8 to 10 percent. 
However, this is for `-fstack-protector-all` which presumably doesn’t have as much overhead 
as `-fstack-protector-strong` overhead. Their better solution still has 3.5% overhead. 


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
