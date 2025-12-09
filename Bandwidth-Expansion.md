# Contents

- [Overview](#overview)
- [Tools](#tools)
  - [bwactl](#1-bwactl)
    - [Topology](#11-topology)
  - [numactl](#2-numactl)
- [Performance Results](#performance-results)

# Overview

To maximize memory throughput, the interleaving techniques distribute data across each memory module, allowing parallel access simultaneously. In a heterogeneous memory system, each type of memory is recognized as a different NUMA node, and interleaving across these memory nodes can also expand peak throughput. For effective memory interleaving between memory modules with different performance characteristics, a new mempolicy called [weighted interleaving](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=dce41f5ae2539d1c20ae8de4e039630aec3c3f3c) has landed into upstream linux kernel v6.9 (it was co-developed by MemVerge).

Conventional NUMA memory interleaving allocates pages to each memory at the same rate in a round-robin manner. However, performance differences between memory devices can refrain the utilization of high-speed memory, which could cause overall degradation of the system performance.

Weighted interleaving is a new memory policy that increases the memory utilization of high-speed memory by determining `weight` based on the bandwidth differences between the memory nodes. By allocating pages to each memory according to its bandwidth ratio, it can increase total memory throughput and reduce average latency in bandwidth-hungry system.

![bandwidth_expansion_diagram](images/bw_aware_diagram.png)

# Tools

Weighted interleaving can be applied using the `numactl` and `bwactl` tools.

![weighted_interleaving](./images/weighted_interleaving.png)

## 1. bwactl

It is important that accurate `weight` values are provided for effective use of weighted interleaving. HMSDK provides `bwactl.py` tool, which automatically calculates the bandwidth ratio based on actual measurements using  [Intel MLC(Memory Latency Checker)](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html). The calculated weights among NUMA nodes are written to `/sys/kernel/mm/mempolicy/weighted_interleave/nodeN` where `N` are node numbers.
To maximize memory throughput with weighted interleaving, the tool automatically
recognizes socket boundaries and calculates bandwidth ratios independently for
each socket. This ensures that memory interleaving remains localized to each
socket while maintaining balanced utilization of high-bandwidth memory, even in
multi-socket systems.

```mermaid
flowchart LR
 subgraph N0["node0"]
    direction TB
        CPU0["CPU0"]
        DRAM0["DRAM0"]
  end
 subgraph N2["node2"]
    direction TB
        CXL0["CXL0"]
  end
 subgraph S0["Socket 0"]
    direction TB
        N0
        N2
  end
 subgraph N1["node1"]
    direction TB
        CPU1["CPU1"]
        DRAM1["DRAM1"]
  end
 subgraph N3["node3"]
    direction TB
        CXL1["CXL1"]
  end
 subgraph S1["Socket 1"]
    direction TB
        N1
        N3
  end
    N0 --- N2
    N1 --- N3
    S0 -- Interconnect --- S1

     CPU0:::inner
     DRAM0:::inner
     CXL0:::inner
     N0:::node
     N2:::node
     CPU1:::inner
     DRAM1:::inner
     CXL1:::inner
     N1:::node
     N3:::node
     S0:::socket
     S1:::socket
    classDef node fill:#444,stroke:#bbb,stroke-width:1px,color:#fff
    classDef inner fill:#666,stroke:#bbb,stroke-width:1px,color:#fff
```

In the example above, each package (socket) forms an independent weighted
interleaving group consisting of its local DRAM and directly attached CXL memory.
The bandwidth ratio between these nodes is measured within each socket and
applied automatically. This eliminates the need for users to manually restrict
interleaving or bind workloads to a specific CPU node, as the kernel now ensures
that weighted interleaving operates efficiently across all sockets while
preserving locality.

Therefore, `bwactl.py` reads the system topology by running the `lstopo` command and parse the result to get the package layout. For example, when you run `bwactl.py` in a system with the following topology:

```
$ lstopo-no-graphics -p | grep -E 'Machine|Package|NUMANode'
Machine
  Package P#0
    NUMANode P#0    # DRAM
    NUMANode P#2    # CXL
  Package P#1
    NUMANode P#1    # DRAM
    NUMANode P#3    # CXL
```

you can get the following results:

```bash
$ sudo tools/bwactl.py
Bandwidth ratio for all NUMA nodes
from node0 compute cores:
   echo 1 > /sys/kernel/mm/mempolicy/weighted_interleave/node0
   echo 1 > /sys/kernel/mm/mempolicy/weighted_interleave/node2
from node1 compute cores:
   echo 6 > /sys/kernel/mm/mempolicy/weighted_interleave/node1
   echo 5 > /sys/kernel/mm/mempolicy/weighted_interleave/node3
```

Since the `package 0` contains numa `node 0` and `node2`, while `package 1` has numa `node1` and `node3` so the interleaving is expected to be applied among the nodes inside the same package. It updates the optimal interleaving ratio (in this case 1:1 for `node0` and `node2`, 6:5 for `node1` and `node3`) for all nodes with CPU to any nodes with memory directly attached to them. The result may vary based on the system configurations.

### 1.1 Topology

If user wants to change the topology manually for some reasons, `bwactl.py` also provides a way to manually set the topology with `--topology` option. The argument should be 2 level nested set of nodes as follows.

```
  <topology> := [<packages>]
  <packages> := [<node_ids>] | [<node_ids>] "," <packages>
  <node_ids> := <node_id> | <node_id> "," <node_ids>
```

The argument looks like 2 dimensional array list of python, which has greater or equal to 1 length of inner list. For example, the above topology can be represented as `[[0,2],[1,3]]` and you can run the following command.

```bash
$ sudo ./bwactl.py --topology "[[0,2],[1,3]]"
Bandwidth ratio for all NUMA nodes
from node0 compute cores:
   echo 8 > /sys/kernel/mm/mempolicy/weighted_interleave/node0
   echo 3 > /sys/kernel/mm/mempolicy/weighted_interleave/node2
from node1 compute cores:
   echo 8 > /sys/kernel/mm/mempolicy/weighted_interleave/node1
   echo 3 > /sys/kernel/mm/mempolicy/weighted_interleave/node3
```

Another topology example can be used as follows.

```bash
$ sudo ./bwactl.py --topology "[[0],[1,2,3]]"
Bandwidth ratio for all NUMA nodes
from node0 compute cores:
   echo 1 > /sys/kernel/mm/mempolicy/weighted_interleave/node0
from node1 compute cores:
   echo 8 > /sys/kernel/mm/mempolicy/weighted_interleave/node1
   echo 2 > /sys/kernel/mm/mempolicy/weighted_interleave/node2
   echo 3 > /sys/kernel/mm/mempolicy/weighted_interleave/node3
```

The above topology represents the following lstopo like result.

```
$ lstopo-no-graphics -p | grep -E 'Machine|Package|NUMANode'
Machine
  Package P#0
    NUMANode P#0    # DRAM
  Package P#1
    NUMANode P#1    # DRAM
    NUMANode P#2    # CXL
    NUMANode P#3    # CXL
```

## 2. numactl

`numactl` can apply weighted interleaving policy for each process. The next version after 2.0.18 of `numactl` will provide the `-w`/`--weighted-interleave` option as follows. Its usage is same as `i`/`--interleave` option and node IDs for interleaving should be given together.

```
  --weighted-interleave=nodes, -w nodes
         Set a weighted memory interleave policy. Memory will be allocated
         using the weighted ratio for each node, which can be read from 
         /sys/kernel/mm/mempolicy/weighted_interleave/node*.
         When memory cannot be allocated on the current interleave target
         fall back to other nodes.
```

Weighted interleaving automatically recognizes socket-local memory groups and applies the appropriate bandwidth ratio for each socket. This allows workloads to run transparently across multiple sockets without the need for manual CPU or
socket binding. Memory pages are allocated in a weighted manner according to the bandwidth ratio defined in
`/sys/kernel/mm/mempolicy/weighted_interleave/node*`, ensuring optimal use of local DRAM and CXL memory on each socket.

When executed as follows, the program automatically uses all available memory nodes participating in weighted interleaving:

```bash
$ numactl -w all ./program
```

# Multi-Socket Operation of Weighted Interleaving

Weighted interleaving automatically recognizes the physical socket topology of the system and allocates memory within the same socket whenever possible. 
This approach preserves memory locality, minimizes inter-socket traffic, and ensures that each socket operates as an independent interleaving domain.

The overall structure can be represented as follows:

```mermaid
flowchart LR
 subgraph N0["node0"]
    direction TB
        CPU0["CPU0"]
        DRAM0["DRAM0"]
  end
 subgraph N2["node2"]
    direction TB
        CXL0["CXL0"]
  end
 subgraph S0["Socket 0"]
    direction TB
        N0
        N2
  end
 subgraph N1["node1"]
    direction TB
        CPU1["CPU1"]
        DRAM1["DRAM1"]
  end
 subgraph N3["node3"]
    direction TB
        CXL1["CXL1"]
  end
 subgraph S1["Socket 1"]
    direction TB
        N1
        N3
  end
    N0 --- N2
    N1 --- N3
    S0 -- Interconnect --- S1

     CPU0:::inner
     DRAM0:::inner
     CXL0:::inner
     N0:::node
     N2:::node
     CPU1:::inner
     DRAM1:::inner
     CXL1:::inner
     N1:::node
     N3:::node
     S0:::socket
     S1:::socket
    classDef node fill:#444,stroke:#bbb,stroke-width:1px,color:#fff
    classDef inner fill:#666,stroke:#bbb,stroke-width:1px,color:#fff
```

## Single-Socket Operation

In a single-socket environment, weighted interleaving is applied only among the memory nodes that belong to the same socket.
For example, when only **socket0** (CPU 0) is active, memory allocations occur among its local memory nodes **node0 (DRAM0)** and **node2 (CXL0)**.
All allocations stay within the same socket boundary, maintaining complete locality between compute and memory nodes.

## Multi-Socket Operation

In a multi-socket environment, each socket forms its own independent weighted interleaving group.
When a task is running on **CPU 0**, allocations are distributed among **node0** and **node2**, both of which belong to the same socket.
When a task is running on **CPU 1**, allocations are handled by **node1** and **node3**, which are local to that socket.

Each socket’s interleaving policy operates independently, ensuring that memory allocation remains local to the CPU executing the task.
Cross-socket allocation through the interconnect is avoided unless no eligible local memory node is available.
This behavior maintains optimal memory locality and ensures efficient bandwidth utilization across heterogeneous multi-socket systems.

# Performance Results

The following graph shows the effectiveness of weighted interleaving. The experimental server contains 8 channels of DDR5 with 4 channels of CXL memory, which both have 5200 Mbps. The interleaving ratio was calculated and set with `bwactl.py`, then the system memory throughput was measured using the Intel MLC (Memory Latency Checker) tool. The HMSDK weighted interleaving leads to a 21% and 31% increase in throughput with read-write ratios of 2:1 and 1:1, respectively.

![weighted_result](./images/weighted_result.png)
