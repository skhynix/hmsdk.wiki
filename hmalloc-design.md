The HMSDK provides heterogeneous memory allocation APIs so that users can explicitly specify some memory area to be allocated at desired NUMA nodes.  This can be done by linking `libhmalloc.so` library.  The supported APIs are defined at `hmalloc.h`, which can be simply included to use hmalloc APIs that is explained below.

It would be better to start with glossary for simpler explanation afterwards.

## GLOSSARY

#### HMALLOC APIs

- The **hmalloc APIs** are heterogeneous memory allocation APIs provided by **libhmalloc.so** such as **hmalloc**(3), **hcalloc**(3), **hposix_memalign**(3), **hmmap**(3), etc. All the APIs defined in **hmalloc.h** are **hmalloc APIs**.

#### HMALLOC POOL

- The **hmalloc pool** is specially managed memory areas that can be optionally controlled by **hmctl**(8) tool. If target programs allocate memory using **hmalloc APIs**, then this area is mapped as **hmalloc pool**. This **hmalloc pool** has no effect if the target program runs without **hmctl**(8), but if it runs with **hmctl**(8) attached, then the memory policy of this area can be changed based on the usage of **hmctl**(8).

#### HMCTL

- The **hmctl**(8) is a tool that controls heterogeneous memory allocation policy. That means it can change the memory policy of **hmalloc pool** allocated by **hmalloc APIs** internally using **mmap**(2) and **mbind**(2). If **hmctl**(8) is attached and **-m**/**--membind** or **-p**/**--preferred** option is given with a valid NUMA node ID, then the **hmalloc pool** memory is allocated from the target node with the given memory policy based on the usage of **hmctl**(8).

## HMALLOC COMPONENTS

### HMALLOC HEADER

Users have to include the hmalloc header `hmalloc.h` before using hmalloc APIs including:

- `hmalloc`, `hcalloc`, `hposix_memalign`, `hmmap`, etc.

### HMALLOC LIBRARY

- The hmalloc library, `libhmalloc.so`, provides heterogeneous memory allocation [APIs](#HMALLOC%20APIs) provided by `hmalloc.h`.

### HMCTL

- The `hmctl` is a user level tool that controls heterogeneous memory allocation policy. Please see HMCTL at GLOSSARY section.


## HMALLOC EXECUTION
```mermaid
graph TD

subgraph hmalloc_APIs
    hmalloc
    hrealloc
    etc1[...]
end
subgraph normal_allocation_APIs
    malloc
    realloc
    etc2[...]
end
subgraph NUMA
    node0
    node1
    etc3[...]
    nodeN
end

p --> normal_allocation_APIs
p("program\n(libhmalloc.so linked)") --> hmalloc_APIs

hmalloc_APIs --> |without hmctl| a("use system default allocator\n(ptmalloc by default)")
hmalloc_APIs --> |hmctl| b(hmalloc pool)
normal_allocation_APIs --> a

b --> |"hmctl mempolicy option\n(e.g. --membind)"|c((mbind)) 
c -.-> node0
c -.-> node1
c -.-> etc3
c -.-> nodeN
```

If a target program does use hmalloc APIs and linked with `libhmalloc.so`, then its normal memory allocation such as `malloc` will allocate dynamic memory using its system default memory allocator, **ptmalloc** in glibc by default. In terms of its internal allocation calls using hmalloc APIs such as `hmalloc`, its behavior depends whether the program runs with `hmctl` or not. If it runs without `hmctl`, then it just simply redirect `hmalloc` to `malloc` calls and that makes it also uses the system default allocator for dynamic memory allocation.

```mermaid
flowchart TD
b("$ ./program") --> d2(("malloc"))--> f2("normal allocation")
b --> e(("hmalloc")) --> d2
```

However, if the target program runs with `hmctl`, then hmalloc API calls use hmalloc pool for dynamic memory allocation. This area is affected by the memory policy options of `hmctl` such as `-m`/`--membind` or `-p`/`--preferred` so that users can use only specific area for dynamic memory allocation from the desired NUMA nodes.

```mermaid
flowchart TD
c("$ hmctl [-p|-m] $NODE_ID ./program") --> d3(("malloc")) -->  f4("normal allocation\n(default memory policy applied)")
c --> e2(("hmalloc"))  --> g("allocation at numa $NODE_ID\n(managed as hmalloc pool)")
```