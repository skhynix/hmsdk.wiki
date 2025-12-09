# Contents

- [Overview](#overview)
- [Installation](#installation)
  - [supported platforms](#supported-platforms)
- [Basic Usage](#basic-usage)

## Overview

`bwprof` is a system-level memory bandwidth profiling tool bundled with HMSDK. It enables real-time monitoring and recording of memory bandwidth usage (DRAM and CXL) across the system, which is useful for:

- Profiling memory bandwidth utilization while workloads are running,
- Analyzing bandwidth bottlenecks in heterogeneous DRAM + CXL memory configurations,
- Capturing NUMA-node or memory-type-specific bandwidth distribution over time.

#### Features

- **Real-time monitoring** of memory bandwidth usage. 
- **Record**: periodically sample and log bandwidth usage to file (for offline analysis / later visualization).
- **Report / Dump / Info**: generate human-readable summaries or raw data dumps from recorded logs.
- Supports both **DRAM and CXL memory**, making it well-suited for heterogeneous memory systems. 



## Installation

#### Supported Platforms

- bwprof is built on top of Intel PCM and currently supports only Intel Xeon processors:
  - Cascade Lake
  - Granite Rapids
  - Sierra Forest

#### Prerequisites

- A Linux system (x86_64) — ideally with NUMA configured.
- A C++ compiler toolchain (e.g., `g++`).

#### Build

```bash
# Clone HMSDK
$ git clone --recursive --shallow-submodules https://github.com/skhynix/hmsdk.git

# Build bwprof
$ cd hmsdk/tools
$ mkdir build && cd build
$ cmake ..
$ make -j
```

## Basic Usage

Run `bwprof` with sudo privileges and `--help` (or `-h`) to see available commands and options.

```bash
$ sudo ./bwprof --help
```

- **top: Monitor bandwidth in real-time (with optional command):**

  ```bash
  $./bwprof top
  ```

- ##### record: Record bandwidth profile (with optional command)

  ```bash
  $ ./bwprof record
  # recording every 10 seconds
  $ ./bwprof record --interval 10 
  # terminate recording when the target program exits
  $ ./bwprof record -- ./target_program
  ```

- ##### report: Display aggregated bandwidth statistics

  ```bash
  $ sudo bwprof record -- numactl -w all ./mlc --peak_injection_bandwidth
  ...
  $ sudo bwprof report  
    Socket0        Throughput   AccessTotal    MemAccess  MediaAccess
                         MB/s            GB        Ratio        Ratio
    DRAM   Read      46484.70       2928.54        62.6%            -
           Write     27824.69       1752.96        37.4%            -
           Total     74309.39       4681.49            -        75.9%
    CXL    Read      14467.94        911.48        61.3%            -
           Write      9148.69        576.37        38.7%            -
           Total     23616.63       1487.85            -        24.1%

    Socket1        Throughput   AccessTotal    MemAccess  MediaAccess
                         MB/s            GB        Ratio        Ratio
    DRAM   Read      46396.18       2922.96        62.5%            -
           Write     27885.73       1756.80        37.5%            -
           Total     74281.91       4679.76            -        75.9%
    CXL    Read      14470.92        911.67        61.2%            -
           Write      9157.04        576.89        38.8%            -
           Total     23627.96       1488.56            -        24.1%
  ```

- **dump: Display raw recorded bandwidth profile**

  ```bash
  $ ./bwprof dump
  ```

- **info: Display system information from recording session**

  ```bash
  $ ./bwprof info
  # system information
  # ==================
  # recorded on : Tue Nov 4 10:33:11 2025
  # cmdline : bwprof record -- numactl -w all ./mlc --peak_injection_bandwidth
  # cpu info : Intel(R) Xeon(R) 6780E
  # number of cpus : 288 / 288 (online/possible)
  # memory info : 1.9 / 2.0 TB (free / total)
  # system load : 0.02 / 2.33 / 8.75 (1 / 5 / 15 min)
  # kernel version : Linux 6.17.0-hmsdk4.0+
  # hostname : srf
  # distro : Ubuntu 22.04.5 LTS
  ```
