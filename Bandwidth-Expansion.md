To maximize memory throughput, the interleaving techniques distribute data across each memory module, allowing parallel access simultaneously. In a heterogeneous memory system, each type of memory is recognized as a different NUMA node, and interleaving across these memory nodes can also expand peak throughput. For effective memory interleaving between memory modules with different performance characteristics, a new mempolicy called [weighted interleaving](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=dce41f5ae2539d1c20ae8de4e039630aec3c3f3c) has landed into upstream linux kernel v6.9 (it was co-developed by MemVerge).

Conventional NUMA memory interleaving allocates pages to each memory at the same rate in a round-robin manner. However, performance differences between memory devices can refrain the utilization of high-speed memory, which could cause overall degradation of the system performance.

Weighted interleaving is a new interleaving policy that increases the memory utilization of high-speed memory by determining `weight` based on the bandwidth differences between the memories. By allocating pages to each memory according to its bandwidth ratio, it can increase total memory throughput and reduce average latency in bandwidth-hungry system. 

![bandwidth_expansion_diagram](images/bw_aware_diagram.png)

# Tools
Weighted interleaving can be applied using the `numactl` and `bwactl` tools.

## 1. bwactl
It is important that accurate `weight` values are provided for effective use of weighted interleaving. HMSDK provides a user tool, `bwactl.py`, which automatically calculates the bandwidth ratio based on actual measurements using  [Intel MLC(Memory Latency Checker)](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html). The result of running this tool is written to the file `/sys/kernel/mm/mempolicy/weighted_interleave/nodeN`
To maximize memory throughput with weighted interleaving, we recommend utilizing the memory bandwidth among memory nodes within the directly linked package, rather than across processor interconnect such as UPI. Therefore, `bwactl.py` reads the system topology by running the `lstopo` command and parse the result to get the package layout.

For example, when you run `bwactl.py` in a system with the following topology: 
```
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
  Machine
    Package P#0
      NUMANode P#0    # DRAM
    Package P#1
      NUMANode P#1    # DRAM
      NUMANode P#2    # CXL
      NUMANode P#3    # CXL
```

## 2. numactl
`numactl` can apply weighted interleaving policy for each process. From version 2.0.18 onwards, `numactl` provides the `-w`/`--weighted-interleave` option. The usage is same as `i`/`--interleave` option and node IDs for interleaving should be given together.

As mentioned in the above bwactl section, weighted interleaving is recommended among memories in the same package to maximize bandwidth. For the same reason, we also recommend specifying not only the weighted interleaving memory node, but also the CPU node where the workload is executed. By doing so, the CPU node where the workload is executed and the memory nodes that use weighted interleaving can be located within the same package. `--cpunodebind`, `-N` option of `numactl` specifies the CPU node on which to run workload. 

When executed as shown below, `numactl` runs the program on `node0`, reads the interleaving weight values from the node0, node2, and node3 files in the `/sys/kernel/mm/mempolicy/weighted_interleave/` directory, and performs weighted interleaving accordingly.
```bash
$ numactl -N 0 -w 0,2,3 ./program
```

# Performance Results

TBD