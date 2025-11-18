# HPC Labs: Complete Educational Guide

**Course:** COL718 - High Performance Computing
**Institution:** IIT Delhi (Fall 2019)
**Instructor:** Prof. Sourav Bansal
**Repository:** https://github.com/heysayan/HPC_Labs
**Course Website:** https://iitd-plos.github.io/col718/

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Prerequisites and Setup](#prerequisites-and-setup)
3. [Lab 0: Instruction Latency and Throughput](#lab-0-instruction-latency-and-throughput)
4. [Lab 1: ROB, PRF, and MLP Measurement](#lab-1-rob-prf-and-mlp-measurement)
5. [Lab 2: SPEC 2017 Benchmark Study](#lab-2-spec-2017-benchmark-study)
6. [Lab 3: Memory Hierarchy Measurement](#lab-3-memory-hierarchy-measurement)
7. [Core Concepts and Techniques](#core-concepts-and-techniques)
8. [Performance Measurement Methodology](#performance-measurement-methodology)
9. [Analysis and Reporting Guidelines](#analysis-and-reporting-guidelines)

---

## Project Overview

### What This Project Is About

This repository contains **four laboratory assignments** designed to teach you how modern CPUs work by **measuring them empirically**. Rather than just reading about CPU architecture, you'll write programs that directly measure:

- How fast individual instructions execute
- How many instructions can execute simultaneously
- How much parallelism the processor can exploit
- How the memory hierarchy is structured and performs

### Educational Philosophy

The labs follow a **hands-on, measurement-driven approach**:

1. **Theory** - Learn about a CPU feature (e.g., Reorder Buffer)
2. **Design** - Create a microbenchmark to measure it
3. **Execute** - Run the benchmark and collect data
4. **Analyze** - Interpret the results
5. **Validate** - Compare with known specifications

### Project Structure

```
HPC_Labs/
├── Lab0/                  # Instruction performance measurement
├── Lab1/                  # Out-of-order processor characterization
├── Lab2_SPEC2017_study/   # Benchmark comparative analysis
└── Lab3/                  # Memory hierarchy exploration
```

Each lab builds on previous knowledge and introduces new measurement techniques.

---

## Prerequisites and Setup

### Required Knowledge

- **C/C++ Programming** - Intermediate level
- **Basic Computer Architecture** - CPU, memory, caches
- **Linux Command Line** - Compiling, running programs
- **Basic Statistics** - Averages, standard deviation

### System Requirements

- **OS:** Linux (x86_64 architecture)
- **Compiler:** GCC/G++ (version 4.8+) or Intel ICC
- **CPU:** x86-64 processor (Intel or AMD)
- **Permissions:** Ability to set CPU frequency (for accurate timing)

### Setting Up Your Environment

1. **Clone the repository:**
   ```bash
   git clone https://github.com/heysayan/HPC_Labs.git
   cd HPC_Labs
   ```

2. **Check your CPU information:**
   ```bash
   lscpu
   cat /proc/cpuinfo
   ```

3. **Install required tools:**
   ```bash
   sudo apt-get install build-essential
   ```

4. **Set CPU governor to performance mode** (prevents frequency scaling):
   ```bash
   sudo cpupower frequency-set -g performance
   ```

---

## Lab 0: Instruction Latency and Throughput

**Location:** `Lab0/hardwaredetect/trunk/`
**Due Date:** August 15, 2019
**Time Required:** 8-12 hours

### Learning Objectives

By completing Lab 0, you will understand:

- The difference between **latency** and **throughput**
- How to use the **RDTSC** instruction for cycle-accurate timing
- How to use **CPUID** to detect CPU features
- How different operand types affect instruction performance
- How to write microbenchmarks that prevent compiler optimization

### Key Concepts

#### Latency vs. Throughput

- **Latency:** Time for one instruction to complete (cycles)
  - Measures dependency chain length
  - Example: ADD has 1-cycle latency (result available next cycle)

- **Throughput:** How many instructions can execute per cycle
  - Measures parallel execution capability
  - Example: 4 ADDs/cycle means throughput = 0.25 cycles/instruction

#### Why They Differ

Modern CPUs use **pipelining** and **multiple execution units**:

```
Cycle:  1    2    3    4    5
        |    |    |    |    |
ADD 1:  [====]                    Latency = 1 cycle
ADD 2:       [====]
ADD 3:            [====]
ADD 4:                 [====]

Result: 4 instructions in 4 cycles = 1 instruction/cycle
```

If the instructions are **independent**, they can overlap. If they're **dependent**, they must wait:

```
Dependent chain:
ADD r1, r1, 1   [====]
ADD r1, r1, 1        [====]      Must wait for r1
ADD r1, r1, 1             [====] Must wait for r1
```

### Program Architecture

#### Main Components

1. **cpuid.cpp** - Detects CPU model, cache sizes, supported features
2. **test_lab0.cpp** - Main measurement code
3. **macro_asm.h** - Defines instruction macros for different operand types
4. **latthpt.h** - Latency/throughput measurement framework

#### How CPUID Works

The `cpuid` program uses the x86 `CPUID` instruction to query CPU information:

```cpp
void cpuid(unsigned int op, unsigned int *eax, unsigned int *ebx,
           unsigned int *ecx, unsigned int *edx) {
    asm volatile("cpuid"
        : "=a"(*eax), "=b"(*ebx), "=c"(*ecx), "=d"(*edx)
        : "a"(op)
    );
}
```

**Key CPUID Functions:**
- `CPUID(0)` - Vendor string (GenuineIntel, AuthenticAMD)
- `CPUID(1)` - Processor features (SSE, AVX support)
- `CPUID(2)` - Cache and TLB descriptors
- `CPUID(4)` - Detailed cache parameters

#### How RDTSC Works

**RDTSC** (Read Time Stamp Counter) reads the CPU's cycle counter:

```cpp
inline unsigned long long rdtsc() {
    unsigned int lo, hi;
    asm volatile("rdtsc" : "=a"(lo), "=d"(hi));
    return ((unsigned long long)hi << 32) | lo;
}
```

**Usage pattern:**
```cpp
unsigned long long start = rdtsc();
// ... code to measure ...
unsigned long long end = rdtsc();
unsigned long long cycles = end - start;
```

**Important:** RDTSC counts CPU cycles, not wall-clock time. Requires fixed CPU frequency!

### Measurement Methodology

#### Measuring Latency (Dependency Chain)

```cpp
// Create dependency chain: each instruction depends on previous
REP10(movl %eax, %ebx)  // 10 dependent MOV instructions

// Expands to:
// movl %eax, %ebx
// movl %eax, %ebx
// ... (10 times)

// Total cycles = 10 × latency_of_MOV
```

**Why this works:** CPU cannot execute next instruction until previous completes.

#### Measuring Throughput (Independent Instructions)

```cpp
// Create independent operations: all can execute in parallel
REP10(movl %eax, %ecx)  // All use different destination registers

// All 10 can execute simultaneously on different execution units
// Total cycles = 10 / throughput_capacity
```

**Why this works:** No dependencies allow maximum parallelism.

#### Dealing with Measurement Overhead

The measurement itself takes time. Subtract it:

```cpp
// Measure overhead
start = rdtsc();
// Empty
end = rdtsc();
overhead = end - start;

// Measure actual work
start = rdtsc();
// ... instructions ...
end = rdtsc();
actual_cycles = (end - start) - overhead;
```

### Operand Types Tested

Lab 0 tests various operand types to understand addressing mode costs:

| Type | Description | Example | Expected Impact |
|------|-------------|---------|-----------------|
| R2R | Register to Register | `mov %eax, %ebx` | Fastest (1 cycle) |
| E2E | Memory to Memory (x86 only) | `mov (%rax), (%rbx)` | Slower (memory access) |
| M2M | MOV memory operations | `mov (%rax), %ebx` | Cache-dependent |
| X2X | XMM register operations | `movaps %xmm0, %xmm1` | SIMD performance |
| Y2Y | YMM register (AVX) | `vmovaps %ymm0, %ymm1` | 256-bit SIMD |

### Building and Running

```bash
cd Lab0/hardwaredetect/trunk/
make clean
make

# Run CPUID detection
./cpuid

# Run latency/throughput tests
./test_lab0

# Run specific tests
./gnuLT
./testCache
```

### Understanding the Output

Typical output format:
```
Instruction: ADD r64, r64
Latency: 1 cycles
Throughput: 0.25 cycles/instruction (4 per cycle)
```

**Interpretation:**
- Latency 1 = result ready in 1 cycle
- Throughput 0.25 = 4 ADDs can execute per cycle (4 ALUs)

### Validation

Compare your measurements with:
1. **Agner Fog's Instruction Tables:** https://www.agner.org/optimize/instruction_tables.pdf
2. **Intel Architecture Manual:** Volume 2 (Instruction Set Reference)
3. **Your CPU specification sheet**

Expected ranges for modern CPUs:
- Integer ADD: 1 cycle latency, 0.25-0.33 throughput
- Integer MUL: 3-4 cycles latency, 1 throughput
- FP ADD: 3-5 cycles latency, 0.5-1 throughput
- Memory loads: 4-5 cycles (L1 hit), much higher for misses

### Common Pitfalls

1. **CPU Frequency Scaling:** Disable turbo boost and set fixed frequency
2. **Compiler Optimization:** The code uses `-O0` or inline assembly to prevent optimization
3. **Too Few Iterations:** Need many iterations to overcome measurement noise
4. **Cache Effects:** Ensure data is in cache for instruction timing
5. **Context Switches:** Run on isolated CPU or with high priority

---

## Lab 1: ROB, PRF, and MLP Measurement

**Location:** `Lab1/`
**Due Date:** September 7, 2019
**Time Required:** 10-15 hours

### Learning Objectives

- Understand **Out-of-Order (OOO) execution** architecture
- Measure **Reorder Buffer (ROB)** capacity
- Determine **Physical Register File (PRF)** size
- Quantify **Memory Level Parallelism (MLP)**
- Learn microbenchmark design for architectural limits

### Background: Out-of-Order Execution

#### Why OOO Exists

In-order processors stall when an instruction must wait:

```
In-Order Execution:
1. LOAD r1, [memory]    # 100 cycles (cache miss!)
2. ADD r2, r3, r4       # Must wait for #1 to decode
3. MUL r5, r6, r7       # Must wait for #2
Total: 103 cycles (wasteful!)
```

OOO processors execute instructions as resources become available:

```
Out-of-Order Execution:
1. LOAD r1, [memory]    # 100 cycles
2. ADD r2, r3, r4       # 1 cycle (executes immediately!)
3. MUL r5, r6, r7       # 4 cycles (executes immediately!)
Total: 100 cycles (overlapped work!)
```

#### Key Components

1. **Reorder Buffer (ROB):**
   - Holds in-flight instructions before retirement
   - Maintains program order for precise exceptions
   - Size determines instruction window

2. **Physical Register File (PRF):**
   - Actual hardware registers (more than ISA defines)
   - Enables register renaming
   - Eliminates false dependencies

3. **Memory Level Parallelism (MLP):**
   - Number of concurrent memory requests
   - Load/Store buffer depth
   - Prefetcher capabilities

### Lab 1 Structure

```
Lab1/
├── Reorder Buffer Size/
│   ├── ROB_dynarr.cpp       # Dynamic array implementation
│   └── ROB_static_arr.cpp   # Static array implementation
├── Physical Register File Int/
│   └── physicalRegFile_int.cpp
├── Physical Register File FP/
│   └── physicalRegFile_FP.cpp
└── Memory Level Parallelism/
    └── memLevelParallelism.cpp
```

### Measuring ROB Capacity

#### The Technique

Fill the ROB with long-latency instructions until it stalls:

```cpp
// Create N long-latency loads
for (int i = 0; i < N; i++) {
    result = array[i];  // Cache miss (100+ cycles each)
}
// Add NOPs to fill remaining ROB entries
REP_215(asm volatile("nop"));
```

**Key insight:** When ROB is full, the processor stalls. By varying N (number of cache misses) and measuring total cycles, we find the ROB capacity.

#### Algorithm

1. Create large array (64MB) that won't fit in cache
2. Shuffle array randomly using Fisher-Yates
3. Use CLFLUSH to ensure cache misses:
   ```cpp
   _mm_clflush(&array[i]);  // Evict from all cache levels
   ```
4. Perform pointer-chasing loads (dependent)
5. Add M NOP instructions
6. Measure total cycles with RDTSC
7. Vary M to find when stalls occur

#### Code Walkthrough: `ROB_static_arr.cpp`

```cpp
// 1. Allocate large array
const int SIZE = 64 * 1024 * 1024 / sizeof(int);
int array[SIZE];

// 2. Shuffle to ensure random access (cache misses)
for (int i = SIZE - 1; i > 0; i--) {
    int j = rand() % (i + 1);
    swap(array[i], array[j]);
}

// 3. Timing loop
auto start = chrono::high_resolution_clock::now();

for (int iter = 0; iter < ITERATIONS; iter++) {
    // Flush cache lines
    for (int i = 0; i < N; i++) {
        _mm_clflush(&array[i]);
    }

    // Load operations (cache misses)
    volatile int temp;
    for (int i = 0; i < N; i++) {
        temp = array[i];
    }

    // Add NOPs to fill ROB
    REP_215(asm volatile("nop"));  // Change 215 to vary
}

auto end = chrono::high_resolution_clock::now();
auto duration = chrono::duration_cast<chrono::nanoseconds>(end - start);
```

#### How to Use

1. **Compile:**
   ```bash
   cd Lab1/Reorder\ Buffer\ Size/
   g++ -O0 -g ROB_static_arr.cpp -o ROB_static
   ```

2. **Run with varying NOP counts:**
   - Edit line 57: Change `REP_215` to `REP_150`, `REP_200`, `REP_250`, etc.
   - Recompile and run each time
   - Record execution time

3. **Plot results:** Execution time vs. NOP count
   - **Before ROB fills:** Time increases linearly
   - **ROB saturates:** Time increases sharply (stalls)
   - **ROB capacity = NOP count at inflection point**

#### Expected Results

Typical Intel processors:
- **Skylake:** ~224 ROB entries
- **Haswell:** ~192 ROB entries
- **Sandy Bridge:** ~168 ROB entries

### Measuring Physical Register File Size

#### The Technique

Modern CPUs use **register renaming** to eliminate false dependencies:

```
Architectural registers: rax, rbx, rcx, ... (16 in x86-64)
Physical registers: p0, p1, p2, ..., pN (100+ in modern CPUs)
```

**Measurement strategy:** Create many ADD operations that produce values but don't retire (stay in ROB).

#### Code Walkthrough: `physicalRegFile_int.cpp`

```cpp
// Create long dependency chain to delay retirement
volatile int temp;
for (int i = 0; i < N; i++) {
    _mm_clflush(&array[i]);  // Ensure cache miss
}

// Timing start
auto start = chrono::high_resolution_clock::now();

// Create many ADDs that can't retire
int r0=0, r1=0, r2=0, r3=0;  // Use multiple registers

REP_160(
    r0 = r0 + 1;  // Each ADD needs a physical register
    r1 = r1 + 1;
    r2 = r2 + 1;
    r3 = r3 + 1;
)

// Force memory dependency (prevents retirement)
for (int i = 0; i < N; i++) {
    temp = array[i];  // Long-latency loads
}

auto end = chrono::high_resolution_clock::now();
```

#### How to Use

1. **Compile:**
   ```bash
   cd Lab1/Physical\ Register\ File\ Int/
   g++ -O0 -g physicalRegFile_int.cpp -o prf_int
   ```

2. **Modify line 52** to change number of ADD instructions (currently 160)

3. **Run and measure:** Plot execution time vs. number of ADDs
   - **Before PRF fills:** Constant time
   - **PRF saturates:** Time increases (register spills)

#### Expected Results

Typical counts:
- **Integer PRF:** 160-180 registers (Intel Skylake)
- **FP/SIMD PRF:** 168-180 registers

### Measuring Memory Level Parallelism

#### The Concept

**MLP:** How many simultaneous memory requests can be outstanding?

Modern CPUs have:
- Load buffers (~72 entries in Intel Skylake)
- Store buffers (~56 entries)
- Hardware prefetchers
- Miss Status Holding Registers (MSHRs)

#### The Technique

Issue N independent loads that all miss cache:

```cpp
volatile int temp1 = array1[0];  // Load 1
volatile int temp2 = array2[0];  // Load 2 (independent!)
volatile int temp3 = array3[0];  // Load 3 (independent!)
// ...
```

If MLP > N, all loads execute in parallel (time = 1 cache miss).
If MLP < N, loads serialize (time = N × cache miss latency).

#### Code Walkthrough: `memLevelParallelism.cpp`

```cpp
const int N = 10;  // Number of concurrent loads (CHANGE THIS)
int* arrays[N];

// Allocate N arrays
for (int i = 0; i < N; i++) {
    arrays[i] = new int[SIZE];
    // Shuffle each array
    random_shuffle(arrays[i], arrays[i] + SIZE);
}

// Timing loop
auto start = chrono::high_resolution_clock::now();

for (int iter = 0; iter < ITERATIONS; iter++) {
    // Flush all arrays
    for (int i = 0; i < N; i++) {
        _mm_clflush(&arrays[i][0]);
    }

    // N independent loads
    volatile int temp;
    temp = arrays[0][0];
    temp = arrays[1][0];
    temp = arrays[2][0];
    // ... repeat N times

    REP_100(asm volatile("nop"));  // Spacing
}

auto end = chrono::high_resolution_clock::now();
```

#### How to Use

1. **Compile:**
   ```bash
   cd Lab1/Memory\ Level\ Parallelism/
   g++ -O0 -g memLevelParallelism.cpp -o mlp
   ```

2. **Vary N (line 58):** Try N = 1, 2, 4, 8, 16, 32, 64

3. **Plot:** Time vs. N
   - **Linear region:** MLP is saturated (each additional load adds latency)
   - **Flat region:** MLP not saturated (loads overlap)
   - **MLP capacity = N where curve bends**

#### Expected Results

- **MLP:** 10-12 concurrent misses (typical)
- **Load buffer depth:** ~70 entries

### Validation Across Machines

Lab 1 requires testing on **three different machines:**

1. **Laptop** - Consumer CPU (e.g., Core i5)
2. **Lab machine** - Workstation CPU (e.g., Core i7)
3. **Server** - High-end CPU (e.g., Xeon)

**Why?** Different microarchitectures have different capacities!

### Analysis Tips

1. **Collect multiple runs:** Take average of 10 measurements
2. **Plot graphs:** Time vs. parameter (NOP count, ADD count, etc.)
3. **Identify inflection points:** Where curve changes slope
4. **Cross-validate:** ROB + PRF should be consistent with each other
5. **Compare with specs:** Intel optimization manuals, wikichip.org

---

## Lab 2: SPEC 2017 Benchmark Study

**Location:** `Lab2_SPEC2017_study/`
**Due Date:** September 26, 2019
**Time Required:** 15-20 hours

### Learning Objectives

- Understand **multiprocessing architectures** (CMP, SMP, SMT)
- Analyze **resource contention** effects
- Measure **performance degradation** under different configurations
- Learn to use industry-standard **SPEC CPU 2017** benchmarks

### Background: Multiprocessing Models

#### 1. Symmetric Multiprocessing (SMP)

Multiple **physically separate processors** sharing main memory:

```
CPU 0          CPU 1
[Core 0]      [Core 0]
[L1 Cache]    [L1 Cache]
[L2 Cache]    [L2 Cache]
     \            /
      \          /
       [Shared Memory Bus]
              |
         [Main Memory]
```

**Characteristics:**
- Completely separate execution resources
- Separate caches (L1, L2, maybe L3)
- Share memory subsystem and interconnect
- Minimal resource contention

#### 2. Chip Multiprocessing (CMP)

Multiple **cores on same chip**, some shared resources:

```
        [Single CPU Die]
     ___________________
    |                   |
    | Core 0   Core 1   |
    | [L1]     [L1]     |
    | [L2]     [L2]     |
    |___________________|
           |
      [Shared L3]
           |
      [Memory Bus]
```

**Characteristics:**
- Shared L3 cache
- Shared memory controllers
- Shared interconnects
- Moderate resource contention (cache, memory bandwidth)

#### 3. Simultaneous Multithreading (SMT / Hyperthreading)

Multiple **logical cores** on one physical core:

```
    [Physical Core]
     _____________
    |   Thread 0  |
    |   Thread 1  | <- Share everything!
    |_____________|
         |
    [Shared ALUs]
    [Shared L1]
    [Shared L2]
```

**Characteristics:**
- Share execution units (ALUs, FPUs, load/store ports)
- Share all cache levels
- Share ROB, register files
- High resource contention possible

### SPEC CPU 2017 Benchmark Suite

**What is SPEC?**
- Standard Performance Evaluation Corporation
- Industry-standard CPU benchmarks
- CPU2017 has 43 benchmarks (integer and floating-point)

**Categories:**
1. **SPECspeed:** Single-threaded, latency-focused
2. **SPECrate:** Multi-threaded, throughput-focused

**Common Benchmarks Used:**

| Benchmark | Type | Description |
|-----------|------|-------------|
| 600.perlbench_s | Integer | Perl interpreter |
| 602.gcc_s | Integer | GNU C compiler |
| 605.mcf_s | Integer | Route planning |
| 620.omnetpp_s | Integer | Network simulation |
| 623.xalancbmk_s | Integer | XML processing |
| 625.x264_s | Integer | Video encoding |
| 631.deepsjeng_s | Integer | Chess AI |
| 641.leela_s | Integer | Go AI |
| 648.exchange2_s | Integer | AI planning |
| 603.bwaves_s | FP | Blast wave simulation |
| 607.cactuBSSN_s | FP | Relativity physics |
| 619.lbm_s | FP | Fluid dynamics |
| 621.wrf_s | FP | Weather prediction |
| 627.cam4_s | FP | Climate modeling |
| 628.pop2_s | FP | Ocean modeling |
| 638.imagick_s | FP | Image processing |
| 644.nab_s | FP | Molecular dynamics |
| 649.fotonik3d_s | FP | Photonics simulation |
| 654.roms_s | FP | Ocean modeling |

### Lab 2 Experimental Design

#### Configuration Matrix

You'll run each benchmark in **4 configurations:**

| Config | Description | Resource Sharing |
|--------|-------------|------------------|
| **Standalone** | Single benchmark, full system | None (baseline) |
| **SMT** | Two benchmarks on SMT cores | All resources |
| **CMP** | Two benchmarks on different physical cores | L3, memory bus |
| **SMP** | Two benchmarks on different processors | Memory bus only |

#### Metrics to Collect

For each configuration, measure:

1. **Execution Time:** Wall-clock time to completion
2. **Slowdown:** `Time_shared / Time_standalone`
3. **IPC (Instructions Per Cycle):** From performance counters
4. **Cache Misses:** L1, L2, L3 miss rates
5. **Memory Bandwidth:** Bytes/second

### Setting Up SPEC 2017

#### Installation

```bash
# Mount SPEC ISO
mkdir /mnt/spec
sudo mount -o loop cpu2017.iso /mnt/spec

# Install
cd /mnt/spec
./install.sh -d /home/user/spec2017

# Set up environment
cd /home/user/spec2017
source shrc
```

#### Configuration File

Create `config/myconfig.cfg`:

```bash
# Compiler settings
CC = gcc
CXX = g++
FC = gfortran

# Optimization flags
COPTIMIZE = -O3 -march=native
CXXOPTIMIZE = -O3 -march=native
FOPTIMIZE = -O3 -march=native

# Output settings
output_format = text
reportable = 0  # Non-reportable runs OK for experiments
```

### Running Experiments

#### Baseline (Standalone)

```bash
# Run single benchmark
runcpu --config=myconfig --iterations=3 600.perlbench_s

# Run all integer benchmarks
runcpu --config=myconfig --iterations=3 intspeed

# Run all FP benchmarks
runcpu --config=myconfig --iterations=3 fpspeed
```

#### SMT Configuration

```bash
# Check CPU topology
lscpu | grep -i thread

# Pin benchmarks to SMT cores (e.g., cores 0 and 1 on same physical core)
taskset -c 0 runcpu --config=myconfig 600.perlbench_s &
taskset -c 1 runcpu --config=myconfig 605.mcf_s &
wait
```

#### CMP Configuration

```bash
# Pin to different physical cores (e.g., cores 0 and 2)
taskset -c 0 runcpu --config=myconfig 600.perlbench_s &
taskset -c 2 runcpu --config=myconfig 605.mcf_s &
wait
```

#### SMP Configuration

```bash
# Pin to cores on different sockets (e.g., cores 0 and 8)
# First, identify NUMA nodes:
numactl --hardware

# Run on different sockets
numactl --cpunodebind=0 runcpu --config=myconfig 600.perlbench_s &
numactl --cpunodebind=1 runcpu --config=myconfig 605.mcf_s &
wait
```

### Collecting Performance Data

#### Using `perf` for Hardware Counters

```bash
# Profile single run
perf stat -e cycles,instructions,cache-misses,cache-references \
    runcpu --config=myconfig 600.perlbench_s

# Detailed cache analysis
perf stat -e L1-dcache-loads,L1-dcache-load-misses,\
LLC-loads,LLC-load-misses,dTLB-loads,dTLB-load-misses \
    runcpu --config=myconfig 600.perlbench_s
```

#### Automated Data Collection Script

```bash
#!/bin/bash
# run_experiments.sh

BENCHMARKS="600.perlbench_s 605.mcf_s 620.omnetpp_s"
CONFIGS="standalone smt cmp smp"

for bench in $BENCHMARKS; do
    for config in $CONFIGS; do
        echo "Running $bench in $config mode..."

        case $config in
            standalone)
                runcpu --config=myconfig --iterations=3 $bench
                ;;
            smt)
                taskset -c 0 runcpu --config=myconfig $bench &
                taskset -c 1 runcpu --config=myconfig $bench &
                wait
                ;;
            cmp)
                taskset -c 0 runcpu --config=myconfig $bench &
                taskset -c 2 runcpu --config=myconfig $bench &
                wait
                ;;
            smp)
                numactl --cpunodebind=0 runcpu --config=myconfig $bench &
                numactl --cpunodebind=1 runcpu --config=myconfig $bench &
                wait
                ;;
        esac

        echo "Completed $bench in $config mode"
    done
done
```

### Analysis Guidelines

#### 1. Calculate Slowdown

For each benchmark and configuration:

```
Slowdown = T_config / T_standalone

Where:
- T_config = execution time in shared configuration (SMT/CMP/SMP)
- T_standalone = execution time running alone
```

**Example:**
- Standalone: 100 seconds
- SMT: 150 seconds
- Slowdown = 150/100 = 1.5× (50% slower)

#### 2. Categorize Benchmarks

Group by characteristics:

**Memory-Intensive:** High cache miss rates
- 605.mcf_s (route planning)
- 619.lbm_s (fluid dynamics)
- Expected: High slowdown in SMT/CMP (cache contention)

**Compute-Intensive:** Low cache miss rates, high IPC
- 631.deepsjeng_s (chess)
- 641.leela_s (Go)
- Expected: Moderate slowdown in SMT (execution unit contention)

**Balanced:** Mix of memory and compute
- 600.perlbench_s
- 602.gcc_s

#### 3. Identify Patterns

Look for trends:

- **SMT worst slowdown:** Resource contention (execution units, caches)
- **CMP moderate slowdown:** L3 cache, memory bandwidth contention
- **SMP minimal slowdown:** Only memory bus contention

**Hypothesis testing:**
- Do memory-intensive benchmarks suffer more in SMT?
- Does pairing two memory-intensive benchmarks cause more slowdown?
- Is there asymmetry (benchmark A slows down more than B)?

#### 4. Create Visualizations

**Suggested plots:**

1. **Slowdown heatmap:** Benchmark × Configuration
2. **Resource utilization:** IPC vs. Cache Miss Rate
3. **Pairing analysis:** Slowdown for different benchmark pairs
4. **Category comparison:** Memory-intensive vs. Compute-intensive

### Expected Results

Typical slowdown ranges:

| Configuration | Memory-Intensive | Compute-Intensive | Balanced |
|---------------|------------------|-------------------|----------|
| SMT | 1.5-2.0× | 1.2-1.4× | 1.3-1.6× |
| CMP | 1.2-1.5× | 1.05-1.15× | 1.1-1.3× |
| SMP | 1.05-1.15× | 1.0-1.05× | 1.02-1.1× |

### Report Requirements

Your Lab 2 report should include:

1. **Methodology:** How you ran experiments, what configurations
2. **Raw Data:** Tables of execution times, slowdowns
3. **Analysis:** Patterns, correlations, explanations
4. **Visualizations:** Graphs showing trends
5. **Conclusions:** What you learned about resource sharing

---

## Lab 3: Memory Hierarchy Measurement

**Location:** `Lab3/`
**Due Date:** October 11, 2019
**Time Required:** 12-16 hours

### Learning Objectives

- Empirically **reverse-engineer** memory hierarchy parameters
- Understand how **cache behavior** affects performance
- Learn **pointer-chasing** technique for measuring latency
- Measure **TLB** and **page table** effects
- Validate measurements against actual specifications

### Background: Memory Hierarchy

#### The Memory Pyramid

```
Speed          Size          Example
Fast    +---------------+
|       |  Registers    |    32 × 64-bit (Intel)
|       +---------------+
|       |  L1 Cache     |    32 KB per core
|       +---------------+
|       |  L2 Cache     |    256 KB per core
|       +---------------+
|       |  L3 Cache     |    8 MB shared
|       +---------------+
|       |  Main Memory  |    16 GB
|       +---------------+
Slow    |  SSD/Disk     |    512 GB
        +---------------+
        Small        Large
```

#### Why Caches Exist

**The Problem:** Memory is 100× slower than CPU

Example latencies:
- Register access: 0 cycles (instantaneous)
- L1 cache: 4 cycles (~1 ns)
- L2 cache: 12 cycles (~3 ns)
- L3 cache: 40 cycles (~10 ns)
- Main memory: 200 cycles (~50 ns)
- SSD: 50,000 cycles (~20 µs)

**The Solution:** Locality of reference
- **Temporal locality:** Recently accessed data likely reused
- **Spatial locality:** Nearby data likely accessed together

#### Cache Organization

**Cache Line (Block):** Minimum transfer unit (typically 64 bytes)

**Set-Associative Cache:**
```
Address breakdown:
+------+-----+--------+
| Tag  | Set | Offset |
+------+-----+--------+

Example: 32 KB cache, 64-byte lines, 8-way associative
- 512 lines total (32 KB / 64 bytes)
- 64 sets (512 lines / 8 ways)
- 6-bit offset (log2(64))
- 6-bit set index (log2(64))
```

**Associativity:** How many lines can store same set

```
Direct-mapped (1-way):
Set 0: [   ]
Set 1: [   ]
Set 2: [   ]

4-way associative:
Set 0: [   ][   ][   ][   ]
Set 1: [   ][   ][   ][   ]

Fully associative:
All lines in one set: [   ][   ][   ]...[   ]
```

**Higher associativity = fewer conflicts, but slower lookup**

### Parameters to Measure

Lab 3 aims to find:

1. **Number of cache levels** (typically 3: L1, L2, L3)
2. **Size of each cache level**
3. **Cache line size** (block size)
4. **Associativity** of each level
5. **Miss penalty** for each level
6. **TLB entries** (Translation Lookaside Buffer)
7. **Page size**
8. **Page fault time**

### Measurement Techniques

#### Technique 1: Latency vs. Working Set Size

**Principle:** Access array of varying size, measure average latency

```cpp
for (int size = 1KB; size <= 64MB; size *= 2) {
    // Access 'size' bytes randomly
    // Measure average latency per access
}
```

**Expected behavior:**

```
Latency
  ^
  |                                     Main Memory
  |                                +-----------------
  |                          L3    |
  |                     +----------+
  |             L2      |
  |         +----------+
  |   L1    |
  +--------+
  +---------------------------------------------> Working Set Size
      32KB   256KB    8MB               64MB
```

**Why this works:**
- Size < L1: All accesses hit L1 (4 cycles)
- Size > L1, < L2: Some miss L1, hit L2 (12 cycles)
- Size > L2, < L3: Miss L2, hit L3 (40 cycles)
- Size > L3: Miss all caches, hit DRAM (200 cycles)

**Cache size = Working set where latency jumps**

#### Technique 2: Stride-Based Access

**Principle:** Vary stride to determine cache line size

```cpp
for (int stride = 1; stride <= 4096; stride *= 2) {
    for (int i = 0; i < array_size; i += stride) {
        access(array[i]);
    }
}
```

**Expected behavior:**

```
Latency
  ^
  |
  |             Cache line size
  |                  |
  |                  v
  +----+
  |    |            +-----------------
  |    |            |
  |    |            |
  +----+----+----+--+----+----+----+--> Stride
       4    8   16  32  64  128  256 bytes
```

**Why this works:**
- Stride < line size: Multiple accesses per line (low latency)
- Stride = line size: One access per line (moderate latency)
- Stride > line size: Waste bandwidth (same latency)

**Cache line size = Stride where latency plateaus**

#### Technique 3: Pointer Chasing

**Principle:** Create dependency chain to force serialization

```cpp
struct Node {
    Node* next;
    char padding[56];  // Total = 64 bytes (cache line)
};

// Create linked list with specific stride
Node* current = head;
for (int i = 0; i < iterations; i++) {
    current = current->next;  // Dependent load
}
```

**Why this works:**
- Each load depends on previous: **serializes** memory accesses
- Measures **latency**, not throughput
- Prevents prefetching (unpredictable pattern)

**Critical for accurate latency measurement!**

### Code Walkthrough: `cache.c`

#### Overall Structure

```c
#define ARRAY_MIN (1 * 1024)        // 1 KB
#define ARRAY_MAX (16 * 1024 * 1024) // 16 MB
#define STRIDE_MIN 1
#define STRIDE_MAX (ARRAY_MAX / 2)

int main() {
    // For each array size (1KB to 16MB)
    for (int size = ARRAY_MIN; size <= ARRAY_MAX; size *= 2) {

        // For each stride (1 byte to size/2, powers of 2)
        for (int stride = STRIDE_MIN; stride <= STRIDE_MAX; stride *= 2) {

            // Allocate array
            char* array = malloc(size);

            // Create pointer-chasing pattern
            setup_pointer_chain(array, size, stride);

            // Measure latency
            double latency = measure_latency(array, size, stride);

            // Output: size, stride, latency
            printf("%d,%d,%f\n", size, stride, latency);

            free(array);
        }
    }
}
```

#### Pointer Chain Setup

```c
void setup_pointer_chain(char* array, int size, int stride) {
    int num_elements = size / stride;

    // Create list of indices
    int* indices = malloc(num_elements * sizeof(int));
    for (int i = 0; i < num_elements; i++) {
        indices[i] = i * stride;
    }

    // Shuffle randomly (Fisher-Yates)
    for (int i = num_elements - 1; i > 0; i--) {
        int j = rand() % (i + 1);
        int temp = indices[i];
        indices[i] = indices[j];
        indices[j] = temp;
    }

    // Create circular linked list
    for (int i = 0; i < num_elements - 1; i++) {
        *(char**)(&array[indices[i]]) = &array[indices[i + 1]];
    }
    *(char**)(&array[indices[num_elements - 1]]) = &array[indices[0]];

    free(indices);
}
```

**This creates a random walk through memory with specified stride!**

#### Latency Measurement

```c
double measure_latency(char* array, int size, int stride) {
    struct timespec start, end;

    // Warmup (fill caches)
    char* p = array;
    for (int i = 0; i < 1000; i++) {
        p = *(char**)p;
    }

    // Measure
    int iterations = 10000000;  // 10 million
    clock_gettime(CLOCK_MONOTONIC_RAW, &start);

    p = array;
    for (int i = 0; i < iterations; i++) {
        p = *(char**)p;  // Chase pointer
    }

    clock_gettime(CLOCK_MONOTONIC_RAW, &end);

    // Prevent optimization
    if (p == NULL) printf("Impossible\n");

    // Calculate latency per access
    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_nsec - start.tv_nsec) / 1e9;
    return elapsed / iterations;
}
```

#### Overhead Subtraction

```c
// Measure loop overhead
struct timespec start, end;
clock_gettime(CLOCK_MONOTONIC_RAW, &start);
for (int i = 0; i < iterations; i++) {
    asm volatile("");  // Prevent optimization
}
clock_gettime(CLOCK_MONOTONIC_RAW, &end);
double overhead = calculate_time(start, end);

// Actual measurement - overhead
double net_latency = measured_latency - overhead;
```

### Code Walkthrough: `cache_assoc.c`

**Purpose:** Measure cache associativity specifically

**Key Difference from `cache.c`:**
- Fixed stride (typically 8KB or cache size / associativity)
- Varies number of active elements
- Identifies conflict misses

#### How Associativity Affects Performance

**Example:** 32 KB cache, 64-byte lines, 8-way associative

- Total lines: 512
- Sets: 64
- Each set holds 8 lines

**Access pattern:** Stride = 8KB (128 × 64 bytes)

```
Access 1: Address 0      -> Set 0
Access 2: Address 8KB    -> Set 0  (same set!)
Access 3: Address 16KB   -> Set 0  (same set!)
...
Access 8: Address 56KB   -> Set 0  (fills set)
Access 9: Address 64KB   -> Set 0  (conflict! evict one)
```

**Observation:**
- Accesses 1-8: All hit (fit in 8-way set)
- Access 9+: Start missing (exceed associativity)

#### Modified Measurement Loop

```c
#define FIXED_STRIDE (8 * 1024)  // 8 KB

for (int size = ARRAY_MIN; size <= ARRAY_MAX; size *= 2) {

    char* array = malloc(size);

    // Use fixed stride
    setup_pointer_chain(array, size, FIXED_STRIDE);

    // Measure latency
    double latency = measure_latency(array, size, FIXED_STRIDE);

    // Number of active cache lines
    int num_lines = size / FIXED_STRIDE;

    printf("%d,%d,%f\n", size, num_lines, latency);

    free(array);
}
```

#### Interpreting Results

Plot: Latency vs. Number of Active Lines

```
Latency
  ^
  |                    +-- Associativity limit
  |                    |
  |                    v
  +--------------------+--------
  |                    |
  |                    |  Conflict misses!
  |                    |
  +----+----+----+----+----+----+-> Active Lines
       2    4    6    8   10   12

Associativity = 8 (where latency increases)
```

### Running Lab 3 Programs

#### Compile and Run `cache.c`

```bash
cd Lab3/
gcc -O2 cache.c -o cache -lrt

# Run (takes 5-10 minutes)
./cache > cache_data.csv

# Analyze
python3 analyze_cache.py cache_data.csv
```

#### Compile and Run `cache_assoc.c`

```bash
gcc -O2 cache_assoc.c -o cache_assoc -lrt

# Run
./cache_assoc > assoc_data.csv

# Analyze
python3 analyze_assoc.py assoc_data.csv
```

### Analysis and Visualization

#### Python Analysis Script Example

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Load data
df = pd.read_csv('cache_data.csv', names=['size', 'stride', 'latency'])

# Plot latency vs size for each stride
fig, ax = plt.subplots(figsize=(12, 6))

for stride in df['stride'].unique():
    subset = df[df['stride'] == stride]
    ax.plot(subset['size'] / 1024, subset['latency'] * 1e9,
            marker='o', label=f'Stride {stride}')

ax.set_xscale('log', base=2)
ax.set_xlabel('Array Size (KB)')
ax.set_ylabel('Latency (ns)')
ax.set_title('Memory Latency vs Array Size')
ax.legend()
ax.grid(True)
plt.savefig('cache_hierarchy.png')

# Identify cache sizes (where latency increases)
stride_64 = df[df['stride'] == 64]
latencies = stride_64['latency'].values
sizes = stride_64['size'].values

# Find jumps (derivative)
diffs = np.diff(latencies)
threshold = np.mean(diffs) + 2 * np.std(diffs)
jumps = np.where(diffs > threshold)[0]

print("Detected cache sizes:")
for idx in jumps:
    print(f"  {sizes[idx] / 1024} KB")
```

### Determining Specific Parameters

#### 1. Number of Cache Levels

**Method:** Count latency plateaus in size vs. latency graph

```python
def count_levels(sizes, latencies):
    # Cluster latencies into groups
    from sklearn.cluster import KMeans
    kmeans = KMeans(n_clusters=4)  # Assume max 4 levels
    labels = kmeans.fit_predict(latencies.reshape(-1, 1))
    return len(set(labels))
```

**Expected:** 3-4 levels (L1, L2, L3, DRAM)

#### 2. Size of Each Level

**Method:** Identify working set where latency jumps

```python
def find_cache_size(sizes, latencies):
    diffs = np.diff(latencies)
    jumps = np.where(diffs > threshold)[0]
    return sizes[jumps]
```

**Validation:** Compare with `lscpu` output

```bash
$ lscpu | grep cache
L1d cache:           32 KiB
L1i cache:           32 KiB
L2 cache:            256 KiB
L3 cache:            8 MiB
```

#### 3. Cache Line Size

**Method:** Find stride where latency plateaus

```python
def find_line_size(strides, latencies):
    # Find smallest stride with max latency
    max_lat = max(latencies)
    candidates = strides[latencies >= 0.9 * max_lat]
    return min(candidates)
```

**Expected:** 64 bytes (modern x86)

**Validation:**
```bash
$ getconf LEVEL1_DCACHE_LINESIZE
64
```

#### 4. Associativity

**Method:** Use `cache_assoc.c` data, find where latency increases

```python
def find_associativity(num_lines, latencies):
    diffs = np.diff(latencies)
    jump = np.argmax(diffs)
    return num_lines[jump]
```

**Expected:**
- L1: 8-way
- L2: 4-way or 8-way
- L3: 12-way to 16-way (inclusive cache)

#### 5. Miss Penalties

**Method:** Measure latency difference between levels

```python
def miss_penalties(latencies):
    # Assume latencies are sorted by cache level
    l1_lat = latencies[0]  # Smallest working set
    l2_lat = latencies[1]
    l3_lat = latencies[2]
    mem_lat = latencies[3]

    l1_miss_penalty = l2_lat - l1_lat
    l2_miss_penalty = l3_lat - l2_lat
    l3_miss_penalty = mem_lat - l3_lat

    return {
        'L1 miss': l1_miss_penalty,
        'L2 miss': l2_miss_penalty,
        'L3 miss': l3_miss_penalty
    }
```

**Expected:**
- L1 miss: 8-12 cycles
- L2 miss: 20-40 cycles
- L3 miss: 150-200 cycles

#### 6. TLB Entries

**Method:** Similar to cache, but use very large strides (page-aligned)

```c
// Modified code to test TLB
#define PAGE_SIZE 4096
#define STRIDE PAGE_SIZE

// Access pattern that ensures each access is on different page
for (int i = 0; i < array_size; i += PAGE_SIZE) {
    access(array[i]);
}
```

**Analysis:** Latency jump when number of pages exceeds TLB entries

**Expected:**
- L1 DTLB: 64 entries
- L2 TLB: 1536 entries

#### 7. Page Size

**Method:** Minimum stride that causes TLB misses

**Validation:**
```bash
$ getconf PAGESIZE
4096
```

#### 8. Page Fault Time

**Method:** Access unmapped memory, measure fault handling

```c
// Allocate large region
size_t huge = 10 * 1024 * 1024 * 1024ULL;  // 10 GB
char* region = mmap(NULL, huge, PROT_READ | PROT_WRITE,
                    MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

// Access first byte of each page (triggers page fault)
for (size_t i = 0; i < huge; i += PAGE_SIZE) {
    region[i] = 0;  // Page fault!
}
```

**Expected:** 1-5 microseconds per fault

### Validation

#### Compare Against Known Specifications

1. **CPU-Z** (Windows) or **lscpu** (Linux)
2. **Intel ARK:** https://ark.intel.com/
3. **WikiChip:** https://en.wikichip.org/
4. **Manufacturer datasheets**

#### Example Validation Table

| Parameter | Measured | Actual | Match? |
|-----------|----------|--------|--------|
| L1 Data Size | 32 KB | 32 KB | ✓ |
| L2 Size | 256 KB | 256 KB | ✓ |
| L3 Size | 8 MB | 8 MB | ✓ |
| Line Size | 64 B | 64 B | ✓ |
| L1 Assoc | 8-way | 8-way | ✓ |
| L2 Assoc | 4-way | 4-way | ✓ |
| L3 Assoc | 16-way | 16-way | ✓ |

### Common Issues and Solutions

#### Issue 1: Noisy Measurements

**Symptoms:** Erratic latency values, inconsistent results

**Solutions:**
- Disable CPU frequency scaling (use performance governor)
- Disable turbo boost
- Run on isolated CPU core
- Increase measurement iterations
- Reboot machine before testing

```bash
# Set performance governor
sudo cpupower frequency-set -g performance

# Disable turbo
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# Isolate CPU core (add to kernel command line)
isolcpus=1
```

#### Issue 2: Prefetcher Interference

**Symptoms:** Latency lower than expected, no clear cache boundaries

**Solutions:**
- Use pointer chasing (prevents prefetching)
- Random access patterns
- Disable hardware prefetchers (if possible)

```bash
# Disable prefetchers (Intel, requires MSR access)
sudo modprobe msr
sudo wrmsr -a 0x1a4 0xf  # Disable all prefetchers
```

#### Issue 3: Virtual vs. Physical Addresses

**Symptoms:** TLB measurements incorrect

**Solutions:**
- Use huge pages (2MB or 1GB)
- Understand that modern CPUs use virtually-indexed, physically-tagged caches

```c
// Allocate huge pages
char* region = mmap(NULL, size, PROT_READ | PROT_WRITE,
                    MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB, -1, 0);
```

### Advanced Topics

#### Inclusive vs. Exclusive Caches

**Inclusive:** L3 contains copy of all L1/L2 data
**Exclusive:** Each level holds unique data

**Detection:** Measure total cache capacity vs. sum of individual levels

#### Cache Replacement Policies

**LRU (Least Recently Used):** Evict oldest
**Random:** Random eviction
**LFU (Least Frequently Used):** Evict least accessed

**Detection:** Craft access patterns that behave differently under each policy

#### Non-Uniform Memory Access (NUMA)

**Multi-socket systems:** Memory attached to specific CPUs

**Measurement:**
```bash
# Check NUMA topology
numactl --hardware

# Measure local vs. remote memory latency
numactl --cpunodebind=0 --membind=0 ./cache  # Local
numactl --cpunodebind=0 --membind=1 ./cache  # Remote
```

---

## Core Concepts and Techniques

### 1. Cycle-Accurate Timing with RDTSC

#### What is RDTSC?

**RDTSC** = Read Time Stamp Counter

- 64-bit counter incremented every CPU cycle
- Available since Pentium (1993)
- Accessible from user space (no syscall needed)

#### Basic Usage

```c
#include <stdint.h>

static inline uint64_t rdtsc(void) {
    uint32_t lo, hi;
    asm volatile("rdtsc" : "=a"(lo), "=d"(hi));
    return ((uint64_t)hi << 32) | lo;
}

// Measure code
uint64_t start = rdtsc();
// ... code to measure ...
uint64_t end = rdtsc();
uint64_t cycles = end - start;
```

#### Challenges and Solutions

**Challenge 1: Out-of-Order Execution**

Modern CPUs reorder instructions. RDTSC might execute before/after intended point.

**Solution: Memory Fences**

```c
static inline uint64_t rdtsc_begin(void) {
    uint32_t lo, hi;
    asm volatile(
        "lfence\n\t"           // Load fence (wait for all loads)
        "rdtsc\n\t"
        : "=a"(lo), "=d"(hi)
    );
    return ((uint64_t)hi << 32) | lo;
}

static inline uint64_t rdtsc_end(void) {
    uint32_t lo, hi;
    asm volatile(
        "rdtscp\n\t"           // RDTSCP (serializing variant)
        "mov %%edx, %0\n\t"
        "mov %%eax, %1\n\t"
        "lfence\n\t"
        : "=r"(hi), "=r"(lo)
        :: "%rax", "%rdx", "%rcx"
    );
    return ((uint64_t)hi << 32) | lo;
}
```

**Challenge 2: Frequency Scaling**

RDTSC counts **reference cycles**, not **actual CPU frequency**.

Modern CPUs change frequency (turbo boost, power saving).

**Solution:**
```bash
# Lock to base frequency
sudo cpupower frequency-set -d 2.0GHz -u 2.0GHz -g performance
```

**Challenge 3: Multi-core Synchronization**

TSC might not be synchronized across cores.

**Solution:** Pin process to single core

```c
#define _GNU_SOURCE
#include <sched.h>

void pin_to_core(int core) {
    cpu_set_t set;
    CPU_ZERO(&set);
    CPU_SET(core, &set);
    sched_setaffinity(0, sizeof(set), &set);
}
```

#### Best Practices

1. **Warmup:** Run code once before measuring (fill caches, TLB)
2. **Multiple runs:** Average 10-100 measurements
3. **Outlier removal:** Discard top/bottom 10%
4. **Statistical analysis:** Report mean, median, standard deviation

### 2. Preventing Compiler Optimization

#### The Problem

Compilers are smart! They might:
- Remove "unused" code
- Reorder operations
- Combine operations
- Cache values in registers

```c
// Example: Compiler might optimize away!
for (int i = 0; i < 1000000; i++) {
    int x = i * 2;  // Never used -> removed
}
```

#### Solution 1: Volatile

```c
volatile int x = 0;
for (int i = 0; i < 1000000; i++) {
    x = i * 2;  // Must write to memory each time
}
```

**Effect:** Forces memory read/write, prevents register caching

#### Solution 2: Inline Assembly

```c
int result;
for (int i = 0; i < 1000000; i++) {
    asm volatile("nop" ::: "memory");  // Memory barrier
    result = i * 2;
}
```

**Effect:** Prevents reordering across assembly statement

#### Solution 3: Opaque Function Calls

```c
void escape(void* p) {
    asm volatile("" : : "g"(p) : "memory");
}

void clobber() {
    asm volatile("" : : : "memory");
}

// Usage
int* data = malloc(size);
escape(data);  // Compiler assumes data might be read
// ... benchmark ...
clobber();     // Compiler assumes all memory modified
```

#### Solution 4: Compiler Barriers

```c
#define COMPILER_BARRIER() asm volatile("" ::: "memory")

int x = expensive_compute();
COMPILER_BARRIER();  // Prevent hoisting/sinking
use(x);
```

### 3. Cache Line Alignment

#### Why It Matters

**False Sharing:** Multiple threads accessing different variables on same cache line

```c
// BAD: counter1 and counter2 likely share cache line
struct {
    int counter1;  // Offset 0
    int counter2;  // Offset 4 (same 64-byte line!)
} shared;

// Thread 1 writes counter1 -> invalidates line for Thread 2
// Thread 2 writes counter2 -> invalidates line for Thread 1
// Ping-pong effect! Slow!
```

**Solution: Padding**

```c
#define CACHE_LINE_SIZE 64

struct {
    int counter1;
    char pad1[CACHE_LINE_SIZE - sizeof(int)];
    int counter2;
    char pad2[CACHE_LINE_SIZE - sizeof(int)];
} shared;

// Now counter1 and counter2 on separate cache lines
```

**Or use C11/C++11 alignment:**

```c
struct alignas(64) {
    int counter1;
} thread1_data;

struct alignas(64) {
    int counter2;
} thread2_data;
```

### 4. Memory Barriers and Fences

#### Types of Memory Operations

1. **Load:** Read from memory
2. **Store:** Write to memory

#### Reordering Issues

CPUs and compilers can reorder:
- Load-Load
- Load-Store
- Store-Load
- Store-Store

**Example problem:**

```c
// Thread 1
data = 42;        // Store
flag = true;      // Store

// Thread 2
if (flag) {       // Load
    use(data);    // Load - might see data = 0!
}
```

CPU might reorder Thread 1's stores: `flag = true` before `data = 42`.

#### x86 Memory Ordering

x86 is **strongly ordered:**
- Loads not reordered with loads
- Stores not reordered with stores
- Stores not reordered with earlier loads
- **Loads MAY be reordered with earlier stores** (Store-Load reordering)

#### Fences

**LFENCE:** Load fence - wait for all prior loads

```c
asm volatile("lfence" ::: "memory");
```

**SFENCE:** Store fence - wait for all prior stores

```c
asm volatile("sfence" ::: "memory");
```

**MFENCE:** Full fence - wait for all loads and stores

```c
asm volatile("mfence" ::: "memory");
```

**Usage in measurements:**

```c
// Prevent loads before RDTSC from affecting timing
asm volatile("lfence");
start = rdtsc();

// ... code to measure ...

// Prevent loads in measured code from leaking after
rdtscp();
asm volatile("lfence");
end = rdtsc_value;
```

### 5. Statistical Analysis of Performance Data

#### Why Statistics Matter

Single measurement = noise!

- Context switches
- Cache state variation
- TLB state
- Branch predictor warmup
- DRAM refresh cycles

**Solution:** Multiple measurements + statistics

#### Collecting Multiple Samples

```c
#define NUM_SAMPLES 100
uint64_t samples[NUM_SAMPLES];

for (int i = 0; i < NUM_SAMPLES; i++) {
    uint64_t start = rdtsc_begin();
    // ... code to measure ...
    uint64_t end = rdtsc_end();
    samples[i] = end - start;
}
```

#### Computing Statistics

```c
double mean(uint64_t* data, int n) {
    uint64_t sum = 0;
    for (int i = 0; i < n; i++) sum += data[i];
    return (double)sum / n;
}

double stddev(uint64_t* data, int n) {
    double m = mean(data, n);
    double sum_sq = 0;
    for (int i = 0; i < n; i++) {
        double diff = data[i] - m;
        sum_sq += diff * diff;
    }
    return sqrt(sum_sq / n);
}

double median(uint64_t* data, int n) {
    // Sort first
    qsort(data, n, sizeof(uint64_t), compare);
    return data[n / 2];
}
```

#### Outlier Removal

**Method 1: Trim extremes**

```c
// Remove top and bottom 10%
qsort(samples, NUM_SAMPLES, sizeof(uint64_t), compare);
int trim = NUM_SAMPLES / 10;
double result = mean(samples + trim, NUM_SAMPLES - 2 * trim);
```

**Method 2: Interquartile Range (IQR)**

```c
double q1 = percentile(samples, NUM_SAMPLES, 25);
double q3 = percentile(samples, NUM_SAMPLES, 75);
double iqr = q3 - q1;

// Remove outliers beyond 1.5 × IQR
double lower = q1 - 1.5 * iqr;
double upper = q3 + 1.5 * iqr;

int filtered_count = 0;
for (int i = 0; i < NUM_SAMPLES; i++) {
    if (samples[i] >= lower && samples[i] <= upper) {
        filtered[filtered_count++] = samples[i];
    }
}
```

#### Reporting Results

Always report:
1. **Mean:** Average value
2. **Median:** Middle value (robust to outliers)
3. **Standard Deviation:** Spread of data
4. **Coefficient of Variation:** `stddev / mean` (normalized variation)
5. **Min/Max:** Range

**Example output:**
```
Instruction latency (100 runs):
  Mean:   1.02 cycles
  Median: 1.00 cycles
  Stddev: 0.15 cycles
  CV:     14.7%
  Range:  [1, 2] cycles
```

---

## Performance Measurement Methodology

### General Workflow

1. **Hypothesis:** What do you want to measure?
2. **Design:** Create microbenchmark targeting that feature
3. **Implement:** Write code with measurement hooks
4. **Validate:** Check that code measures what you think
5. **Execute:** Run multiple times, collect data
6. **Analyze:** Statistical analysis, visualizations
7. **Validate Results:** Compare with known specifications
8. **Report:** Document methodology and findings

### Designing Good Microbenchmarks

#### Principle 1: Isolation

**Goal:** Measure ONE thing at a time

**Bad example:**
```c
// Measures add latency + loop overhead + memory access
for (int i = 0; i < n; i++) {
    array[i] = array[i] + 1;
}
```

**Good example:**
```c
// Isolate add latency only
register int r0 = 0;
REP_1000(r0 = r0 + 1;)  // Pure computation, no memory
```

#### Principle 2: Amplification

**Goal:** Make signal larger than noise

**Bad example:**
```c
start = rdtsc();
x = x + 1;  // Too fast! (~1 cycle, noise ~10 cycles)
end = rdtsc();
```

**Good example:**
```c
start = rdtsc();
REP_10000(x = x + 1;)  // ~10000 cycles, noise negligible
end = rdtsc();
latency = (end - start) / 10000.0;
```

#### Principle 3: Minimalism

**Goal:** Remove everything except what you're measuring

**Bad example:**
```c
for (int i = 0; i < n; i++) {  // Loop counter = overhead
    function_call();            // Call overhead
}
```

**Good example:**
```c
// Unroll loop completely
inline_code();
inline_code();
inline_code();
// ... repeat n times
```

#### Principle 4: Validation

**Goal:** Verify benchmark correctness

**Techniques:**
- **Disassembly:** Check generated assembly
  ```bash
  gcc -S -O2 bench.c -o bench.s
  objdump -d bench
  ```
- **Performance counters:** Verify instruction count
  ```bash
  perf stat -e instructions,cycles ./bench
  ```
- **Known baselines:** Compare with documented values

### Common Pitfalls

#### Pitfall 1: Dead Code Elimination

```c
int sum = 0;
for (int i = 0; i < n; i++) {
    sum += array[i];
}
// sum never used -> entire loop removed!
```

**Solution:**
```c
volatile int sink;
sink = sum;  // Force computation
```

#### Pitfall 2: Constant Folding

```c
int x = 5 * 10;  // Compiler computes at compile time: x = 50
```

**Solution:**
```c
volatile int a = 5;
int x = a * 10;  // Cannot fold (a might change)
```

#### Pitfall 3: Loop Hoisting

```c
for (int i = 0; i < n; i++) {
    result = expensive_function(n);  // Moved outside loop!
}
```

**Solution:**
```c
for (int i = 0; i < n; i++) {
    result = expensive_function(i);  // Depends on i
}
```

#### Pitfall 4: Cache Warming

```c
// First access: cache miss
// Subsequent accesses: cache hits
for (int i = 0; i < n; i++) {
    access(data);
}
```

**Solution:**
```c
// Warmup phase
access(data);

// Measured phase
start = rdtsc();
for (int i = 0; i < n; i++) {
    access(data);
}
end = rdtsc();
```

### Using Hardware Performance Counters

#### What Are Performance Counters?

CPUs have dedicated hardware that counts events:
- Instructions executed
- Cycles elapsed
- Cache misses (L1, L2, L3)
- Branch mispredictions
- TLB misses
- Memory operations

#### Linux `perf` Tool

**Basic usage:**
```bash
# Count events
perf stat ./program

# Profile with specific events
perf stat -e cycles,instructions,cache-misses,cache-references ./program

# Detailed cache analysis
perf stat -e L1-dcache-loads,L1-dcache-load-misses,\
LLC-loads,LLC-load-misses ./program
```

**Example output:**
```
Performance counter stats for './program':

    1,234,567,890  cycles
      987,654,321  instructions      #  0.80  insn per cycle
       12,345,678  cache-references
        1,234,567  cache-misses      # 10.0% of all cache refs

      0.456789012 seconds time elapsed
```

#### Using `perf` from Code (perf_event_open)

```c
#include <linux/perf_event.h>
#include <sys/syscall.h>
#include <unistd.h>

long perf_event_open(struct perf_event_attr *hw_event, pid_t pid,
                     int cpu, int group_fd, unsigned long flags) {
    return syscall(__NR_perf_event_open, hw_event, pid, cpu, group_fd, flags);
}

// Setup counter
struct perf_event_attr pe;
memset(&pe, 0, sizeof(pe));
pe.type = PERF_TYPE_HARDWARE;
pe.size = sizeof(pe);
pe.config = PERF_COUNT_HW_CACHE_MISSES;
pe.disabled = 1;
pe.exclude_kernel = 1;

int fd = perf_event_open(&pe, 0, -1, -1, 0);

// Start counting
ioctl(fd, PERF_EVENT_IOC_RESET, 0);
ioctl(fd, PERF_EVENT_IOC_ENABLE, 0);

// ... code to measure ...

// Stop and read
ioctl(fd, PERF_EVENT_IOC_DISABLE, 0);
long long count;
read(fd, &count, sizeof(count));

printf("Cache misses: %lld\n", count);
close(fd);
```

#### Useful Performance Events

```c
// Hardware events
PERF_COUNT_HW_CPU_CYCLES
PERF_COUNT_HW_INSTRUCTIONS
PERF_COUNT_HW_CACHE_REFERENCES
PERF_COUNT_HW_CACHE_MISSES
PERF_COUNT_HW_BRANCH_INSTRUCTIONS
PERF_COUNT_HW_BRANCH_MISSES

// Cache events
PERF_COUNT_HW_CACHE_L1D | (PERF_COUNT_HW_CACHE_OP_READ << 8) |
    (PERF_COUNT_HW_CACHE_RESULT_MISS << 16)

// Detailed Intel events (requires precise model knowledge)
// See: /sys/devices/cpu/events/
```

---

## Analysis and Reporting Guidelines

### Report Structure

A good lab report should include:

1. **Introduction**
   - Objective of the lab
   - Brief theory background
   - System specifications

2. **Methodology**
   - Experimental design
   - Measurement techniques used
   - Code snippets (key parts)

3. **Results**
   - Raw data (tables)
   - Processed data (statistics)
   - Visualizations (graphs)

4. **Analysis**
   - Interpretation of results
   - Comparison with expected values
   - Explanation of anomalies

5. **Conclusions**
   - Summary of findings
   - Lessons learned
   - Future work

6. **References**
   - CPU specifications
   - Academic papers
   - Online resources

### Effective Visualizations

#### Graph Types

**1. Line Plot: Latency vs. Working Set Size**

```python
plt.plot(sizes, latencies, marker='o')
plt.xscale('log', base=2)
plt.xlabel('Working Set Size (KB)')
plt.ylabel('Latency (ns)')
plt.title('Memory Hierarchy Latency')
plt.grid(True)
```

**Use case:** Showing cache hierarchy levels

**2. Bar Chart: Instruction Latencies**

```python
instructions = ['ADD', 'MUL', 'DIV', 'SQRT']
latencies = [1, 3, 14, 18]
plt.bar(instructions, latencies)
plt.ylabel('Latency (cycles)')
plt.title('Instruction Latencies')
```

**Use case:** Comparing different instructions

**3. Heatmap: Slowdown Matrix**

```python
import seaborn as sns
slowdowns = [[1.0, 1.5, 1.2],
             [1.4, 1.0, 1.3],
             [1.2, 1.3, 1.0]]
sns.heatmap(slowdowns, annot=True, fmt='.2f')
plt.xlabel('Benchmark B')
plt.ylabel('Benchmark A')
plt.title('Co-scheduling Slowdown')
```

**Use case:** Showing benchmark pairing effects

**4. Scatter Plot: IPC vs. Cache Miss Rate**

```python
plt.scatter(cache_misses, ipc)
plt.xlabel('Cache Miss Rate (%)')
plt.ylabel('IPC')
plt.title('Performance vs. Cache Behavior')
```

**Use case:** Correlating two metrics

### Writing About Results

#### Good vs. Bad Examples

**Bad:**
> "The cache was big. L1 was fast. The measurements showed this."

**Good:**
> "The L1 data cache measured 32 KB with an average access latency of 4.2 cycles (±0.3 cycles std dev). This matches the Intel specification of 32 KB with 4-cycle latency for the Skylake microarchitecture."

**Bad:**
> "SMT was slower than SMP."

**Good:**
> "In SMT configuration, the memory-intensive benchmark mcf_s experienced a 1.87× slowdown compared to standalone execution, while in SMP configuration the slowdown was only 1.12×. This 67% difference is attributed to contention for shared execution resources (L1 cache, load ports, ROB entries) in SMT mode, which are not shared in the SMP configuration."

#### Key Principles

1. **Quantify everything:** Use numbers, not vague terms
2. **Include uncertainty:** Report standard deviations
3. **Explain causality:** Don't just state what happened, explain why
4. **Compare to baselines:** Reference specifications or prior work
5. **Be precise:** Distinguish between correlation and causation

### Validating Your Results

#### Cross-Validation Techniques

**1. Specification Comparison**

```
Your measurement:  L1 cache = 32 KB
Intel spec:        L1 cache = 32 KB
✓ Match!
```

**2. Multiple Methodologies**

```
Method 1 (latency-based): ROB = 224 entries
Method 2 (NOP-based):     ROB = 228 entries
Difference: 1.8% ✓ Acceptable
```

**3. Different Machines**

```
Laptop (Core i5-6200U):   L1 = 32 KB
Desktop (Core i7-6700):   L1 = 32 KB
Server (Xeon E5-2680):    L1 = 32 KB
✓ Consistent across platforms
```

**4. Sanity Checks**

```
L1 latency (4 cycles) < L2 latency (12 cycles) ✓
ROB size (224) > Register file (180) ✓
MLP (10) < Load buffer size (72) ✓
```

#### Dealing with Discrepancies

If your results don't match specifications:

1. **Double-check methodology:** Review code, measurement technique
2. **Check assumptions:** Virtual vs. physical addressing, inclusive caches
3. **Consider variations:** Different stepping, microcode version
4. **Read errata:** Known CPU bugs or quirks
5. **Document honestly:** Report discrepancy and possible explanations

---

## Conclusion

This comprehensive guide covers four foundational labs in high-performance computing:

- **Lab 0** taught you to measure instruction-level performance metrics
- **Lab 1** revealed the hidden microarchitectural resources that enable out-of-order execution
- **Lab 2** demonstrated how resource sharing affects multi-program performance
- **Lab 3** showed how to empirically reverse-engineer the memory hierarchy

**Core Skills Developed:**

1. **Low-level programming:** Assembly, intrinsics, volatile, inline asm
2. **Performance measurement:** RDTSC, perf counters, statistical analysis
3. **Microbenchmark design:** Isolation, amplification, validation
4. **Systems understanding:** CPU architecture, caches, memory hierarchy
5. **Scientific methodology:** Hypothesis, experiment, analysis, validation

**Key Takeaways:**

- Modern CPUs are incredibly complex; empirical measurement reveals their behavior
- Careful experimental design is critical for accurate results
- Statistical analysis separates signal from noise
- Multiple validation techniques ensure correctness
- Understanding performance enables optimization

**Further Learning:**

- **Agner Fog's Optimization Manuals:** https://www.agner.org/optimize/
- **Intel Optimization Reference Manual:** https://software.intel.com/content/www/us/en/develop/articles/intel-sdm.html
- **Computer Architecture: A Quantitative Approach** (Hennessy & Patterson)
- **Systems Performance** (Brendan Gregg)

---

## Quick Reference

### Common Commands

```bash
# CPU information
lscpu
cat /proc/cpuinfo

# Cache information
lscpu | grep cache
getconf -a | grep CACHE

# Set performance governor
sudo cpupower frequency-set -g performance

# Disable turbo boost
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# Pin to CPU core
taskset -c 0 ./program

# Performance counters
perf stat -e cycles,instructions,cache-misses ./program

# Disassemble
objdump -d ./program
gcc -S program.c -o program.s
```

### Compilation Flags

```bash
# No optimization (for microbenchmarks)
gcc -O0 -g program.c -o program

# Optimized
gcc -O2 -march=native program.c -o program

# With specific features
gcc -O2 -msse4.2 -mavx2 program.c -o program

# Assembly output
gcc -S -O2 program.c -o program.s

# Link with libraries
gcc program.c -o program -lrt -lpthread
```

### Useful Macros

```c
// REP macro for loop unrolling
#define REP2(x) x x
#define REP4(x) REP2(x) REP2(x)
#define REP8(x) REP4(x) REP4(x)
#define REP10(x) REP8(x) REP2(x)
#define REP100(x) REP10(REP10(x))

// RDTSC with serialization
#define RDTSC_START() ({ \
    unsigned lo, hi; \
    asm volatile("lfence\nrdtsc" : "=a"(lo), "=d"(hi)); \
    ((uint64_t)hi << 32) | lo; \
})

#define RDTSC_END() ({ \
    unsigned lo, hi; \
    asm volatile("rdtscp\nmov %%edx, %0\nmov %%eax, %1\nlfence" \
        : "=r"(hi), "=r"(lo) :: "%rax", "%rdx", "%rcx"); \
    ((uint64_t)hi << 32) | lo; \
})
```

---

**Happy measuring! 🚀**
