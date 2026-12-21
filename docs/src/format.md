# File Formats

DiFloT.jl supports a DIMACS-style representation of discrete-time dynamic network flow instances.

The classical DIMACS minimum-cost flow format (`.min`) is extended by two problem-specific formats, `.mdfp` and `.qfp`.

| Extension | Description | Problem line |
|-----------|-------------|--------------|
| `.min` | Base network | `p min <n> <m>` |
| `.mdfp` | Maximum Dynamic Flow Problem | `p MDFP <n> <m> <T>` |
| `.qfp` | Quickest Flow Problem | `p QFP <n> <m> <F>` |

Here, `n` and `m` denote the number of nodes and arcs, respectively. 
The parameter `T` denotes the time-horizon, and `F` denotes the prescribed demand.

The time-horizon `T` must be a nonnegative integer and the demand `F` a positive integer.

The following examples use the files in the `data/` directory of the repository and assume that Julia is started from the repository root.

## File Structure

An instance may contain four types of records.

| Record | Description |
|--------|-------------|
| `c` | Optional comment |
| `p` | Problem type, network dimensions, and, where applicable, the problem parameter |
| `n` | Source and sink specification |
| `a` | Directed arc |

The signs of the node values identify the source (positive) and the sink (negative).
For the QFP, the demand is specified in the problem line.

Each arc record has the form `a <tail> <head> <lower_bound> <capacity> <transit_time>`.

DiFloT.jl interprets the cost field of the DIMACS `.min` format as the transit time.
The solvers require zero arc lower bounds and nonnegative integer capacities and transit times.


## Base Network (`data/network.min`)

```text
p min 3 3
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

For a base network, specify `T` or `F` explicitly.

```julia
using DiFloT

mdf = solve_max_dynamic_flow_from_file("data/network.min"; T=7)
qf = solve_quickest_flow_from_file("data/network.min"; F=42)

println(mdf.value)  # 85.0
println(qf.time_T)  # 5.0
```

## Maximum Dynamic Flow Problem (`data/network.mdfp`)

```text
p MDFP 3 3 7
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

```julia
using DiFloT

mdf = solve_max_dynamic_flow_from_file("data/network.mdfp")
println(mdf.value)  # 85.0
```

## Quickest Flow Problem (`data/network.qfp`)

```text
p QFP 3 3 42
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

```julia
using DiFloT

qf = solve_quickest_flow_from_file("data/network.qfp")
println(qf.time_T)  # 5.0
```

All three files describe the same network. Only the problem line differs.

## Reading and Writing Instances

The functions `parse_min` and `save_min` provide explicit access to the file interface.

```julia
using DiFloT

net = parse_min("data/network.min")

println(net.num_nodes)  # 3
println(net.num_arcs)   # 3
println(net.source)     # 1
println(net.sink)       # 3
```

A base network can also be used to construct problem-specific instances.

```julia
mdfp = deepcopy(net)
mdfp.problem_type = :MDFP
mdfp.target_value = 7.0
save_min(mdfp, "generated.mdfp")

qfp = deepcopy(net)
qfp.problem_type = :QFP
qfp.target_value = 42.0
save_min(qfp, "generated.qfp")
```

If the file extension is omitted, `save_min` appends the extension corresponding to the problem type.

## Arc Indexing

DiFloT.jl preserves the original arc order, orientation, and multiplicity.
Global arc indices start at one. For each ordered pair of nodes, the parallel index starts at zero.

Consider a separate network with two parallel arcs from node 1 to node 2.

```text
p min 3 4
n 1 1
n 3 -1
a 1 2 0 2 1
a 1 2 0 4 3
a 2 3 0 5 1
a 1 3 0 2 5
```

| Global arc index | Tail | Head | Capacity | Transit time | Parallel index |
|------------------|------|------|----------|--------------|----------------|
| 1 | 1 | 2 | 2 | 1 | 0 |
| 2 | 1 | 2 | 4 | 3 | 1 |
| 3 | 2 | 3 | 5 | 1 | 0 |
| 4 | 1 | 3 | 2 | 5 | 0 |

The same network can be constructed directly from Julia arrays.

```julia
using DiFloT

starts = [1, 1, 2, 1]
ends   = [2, 2, 3, 3]
caps   = [2, 4, 5, 2]
tts    = [1, 3, 1, 5]

net = NetworkInstance(starts, ends, caps, tts; source=1, sink=3)

println(net.arc_indices[(1, 2)])     # [1, 2]
println(net.arcs[1].parallel_index)  # 0
println(net.arcs[2].parallel_index)  # 1
```

