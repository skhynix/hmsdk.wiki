# Performance Results

If the target workloads are bandwidth hungry, then hot data is better to be distributed in DRAM and CXL memory and that is [bandwidth expansion](./Bandwidth-Expansion) mode.

However, if the target workloads are not bandwidth hungry and rather capacity hungry, then hot data shouldn't reside on CXL memory because it will make performance degradation due to the PCIe protocol overheads.

If the target workload can fully fit in DRAM, then it's always better to use DRAM only. But the workload cannot fully fit in DRAM at fast tier, then some hot data can be allocated in CXL memory at slow tier if the DRAM capacity is mostly occupied by some other data and some amount of them can be cold data as [TMO](https://dl.acm.org/doi/10.1145/3503222.3507731) and [TPP](https://dl.acm.org/doi/10.1145/3582016.3582063) papers mentioned. That means there are enough chances the target workloads of our interest can be mainly allocated on CXL memory unfortunately.

The effectiveness of HMSDK's tiered memory management scheme can be useful in this kind of memory pressured situation so our experimental environment allocates some amount of cold data before running and measuring the target workload's execution time.

## 1. Environments

The experimental setup consists of two NUMA nodes, `node0` in 512GB of DRAM and `node1` in 96GB of CXL memory node, which is a cpuless NUMA node.

## 2. Workloads

The evaluation was done using a widely used in-memory database [redis](https://github.com/redis/redis/tree/7.0.0) and [YCSB](https://github.com/brianfrankcooper/YCSB/tree/0.17.0) for generating memory access patterns.

In order to make the memory pressured environment, the cold data is generated using `mmap` and `memset`, then the redis-YCSB workloads are executed.
The YCSB execution time was measured multiple times by gradually increasing 10GB of cold data each execution. In other words, the free space in DRAM gets decreased for each evaluation and that makes more redis data is allocated on CXL memory due to insufficient free space at DRAM.

The HMSDK is compared with 4 different settings as follows:

| Case | Description |
| ---- | ----------- |
| DRAM-only | redis-server uses only local DRAM memory. |
| CXL-only  | redis-server uses only CXL memory. |
| Default   | default memory policy(`MPOL_DEFAULT`). numa balancing disabled. |
| HMSDK | DAMON enabled with `migrate_cold` for DRAM node and `migrate_hot` for CXL node. |

## 3. Results

All the result values are normalized to the execution time of DRAM-only. The DRAM-only execution time is the ideal result without being affected by the performance gap between DRAM and CXL.

![capacity_expansion_graph](./images/capacity_expansion_graph.png)

    The above results show that the "Default" execution time increases as DRAM free space decreases from 80GB to 10GB. This is because, as memory pressure increases, more CXL memory is utilized for the target Redis workload.

    However, the HMSDK results show less slowdown because the `migrate_cold` action at the DRAM node proactively demotes pre-allocated cold data to the CXL node, increasing free space in the DRAM. This creates more opportunities to allocate hot or warm pages of the redis server to the faster DRAM node. Furthermore, the `migrate_hot` action at the CXL node actively promotes hot pages of the redis-server to the DRAM node. As a result, the performance gap between "Default" and "HMSDK" widens as memory pressure increases.

    The following result shows the same information but in a table format.

    |         |      | 80GB | 70GB | 60GB | 50GB | 40GB | 30GB | 20GB | 10GB |
    |---------|------|------|------|------|------|------|------|------|------|
    |DRAM-only| 1.00 |   -  |   -  |   -  |   -  |   -  |   -  |   -  |   -  |
    |CXL-only | 1.19 |   -  |   -  |   -  |   -  |   -  |   -  |   -  |   -  |
    |Default  |   -  | 1.00 | 1.00 | 1.05 | 1.08 | 1.12 | 1.14 | 1.18 | 1.18 |
|HMSDK    |   -  | 1.02 | 1.03 | 1.03 | 1.03 | 1.03 | 1.02 | 1.02 | 1.03 |

Please note that the "HMSDK" results of 80GB and 70GB are a bit worse than "Default" because almost all of redis data is already allocated at the fast DRAM node even for "Default" while "HMSDK" monitoring and migration overheads make it a little bit slower.

The results from 60GB to 10GB clearly show the slowdown of "Default" compared to DRAM grows linearly from `5%`, `8%`, `12%`, `14%`, `18%`, `18%`, but the slowdown of "HMSDK" stays `2%` ~ `3%` in all the cases. In terms of speedup at the highest memory pressured environment, "HMSDK" shows `12.9%` speedup at the worst case compared to the "Default" result.

As a result, having HMSDK's `migrate_cold` and `migrate_hot` actions can enhance the efficiency of tiered memory systems, particularly under high memory pressures, by utilizing HMSDK's operation schemes.
