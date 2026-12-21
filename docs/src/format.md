# File Formats

DiFloT.jl supports a DIMACS-style representation of discrete-time dynamic network flow instances.

The classical DIMACS minimum-cost flow format (`.min`) is extended by two problem-specific formats, `.mdfp` and `.qfp`.

| Extension | Problem type | Parameter |
|-----------|--------------|-----------|
| `.min` | Base network | None required |
| `.mdfp` | Maximum Dynamic Flow Problem | Time-horizon `T` |
| `.qfp` | Quickest Flow Problem | Demand `F` |

## File Structure

An instance may contain four types of records.

| Record | Description |
|--------|-------------|
| `c` | Optional comment |
| `p` | Problem type, network dimensions, and problem parameter |
| `n` | Source and sink specification |
| `a` | Directed arc specification |

### Comment Records

Lines beginning with `c` are ignored by the parser.

```text
c Example network
```

### Problem Record

The problem record specifies the number of nodes `n`, the number of arcs `m`, and, where applicable, the problem parameter.

```text
p min <n> <m>
p MDFP <n> <m> <T>
p QFP <n> <m> <F>
```

The time-horizon `T` must be a nonnegative integer.
The demand `F` must be a positive integer.

### Node Records

Node records identify the source and sink.

```text
n <node> <value>
```

A positive value identifies the source, and a negative value identifies the sink.

For example, the following records specify node 1 as the source and node 3 as the sink.

```text
n 1 1
n 3 -1
```

The magnitudes of these values do not determine the demand of the QFP.

### Arc Records

Each directed arc is specified by

```text
a <tail> <head> <lower_bound> <capacity> <transit_time>
```

For example,

```text
a 1 2 0 10 3
```

defines an arc from node 1 to node 2 with capacity 10 and transit time 3.

The original cost field of the DIMACS minimum-cost flow format is interpreted as the transit time.

The dynamic network flow algorithms require:

- Zero arc lower bounds.
- Nonnegative integer capacities.
- Nonnegative integer transit times.

## Base Network (.min)

A `.min` file specifies the underlying network.

```text
c Parallel-arc example
p min 3 4
n 1 1
n 3 -1
a 1 2 0 2 1
a 1 2 0 4 3
a 2 3 0 5 1
a 1 3 0 2 5
```

When solving a base network directly from a file, the time-horizon or demand must be supplied explicitly.

```julia
using DiFloT

mdf = solve_max_dynamic_flow_from_file(
    "data/parallel.min";
    T=4
)

qf = solve_quickest_flow_from_file(
    "data/parallel.min";
    F=10
)
```

## Maximum Dynamic Flow Problem (.mdfp)

The `.mdfp` format extends the base network by specifying the time-horizon `T` in the problem record.

```text
c Maximum Dynamic Flow Problem
p MDFP 3 4 4
n 1 1
n 3 -1
a 1 2 0 2 1
a 1 2 0 4 3
a 2 3 0 5 1
a 1 3 0 2 5
```

The instance can be solved directly.

```julia
using DiFloT

mdf = solve_max_dynamic_flow_from_file("data/parallel.mdfp")

println(mdf.value)  # 9.0
```

## Quickest Flow Problem (.qfp)

The `.qfp` format extends the base network by specifying the demand `F` in the problem record.

```text
c Quickest Flow Problem
p QFP 3 4 10
n 1 1
n 3 -1
a 1 2 0 2 1
a 1 2 0 4 3
a 2 3 0 5 1
a 1 3 0 2 5
```

The instance can be solved directly.

```julia
using DiFloT

qf = solve_quickest_flow_from_file("data/parallel.qfp")

println(qf.time_T)  # 5.0
```

## Reading and Writing Instances

The functions `parse_min` and `save_min` provide explicit access to the file interface.

```julia
using DiFloT

net = parse_min("data/parallel.min")

println(net.num_nodes)  # 3
println(net.num_arcs)   # 4
println(net.source)     # 1
println(net.sink)       # 3

save_min(net, "network.min")
```

A base network can also be used to construct problem-specific instances.

```julia
mdfp = deepcopy(net)
mdfp.problem_type = :MDFP
mdfp.target_value = 4.0

save_min(mdfp, "network.mdfp")

qfp = deepcopy(net)
qfp.problem_type = :QFP
qfp.target_value = 10.0

save_min(qfp, "network.qfp")
```

When no file extension is supplied, `save_min` automatically appends the extension corresponding to the problem type.

## Arc Indexing

Arcs are stored in their original input order using one-based global arc indices.

Parallel arcs are additionally distinguished by a zero-based parallel index.

For the example network:

| Global arc index | Tail | Head | Parallel index |
|------------------|------|------|----------------|
| 1 | 1 | 2 | 0 |
| 2 | 1 | 2 | 1 |
| 3 | 2 | 3 | 0 |
| 4 | 1 | 3 | 0 |

Path decompositions use global arc indices.

## Example Files

The examples on this page refer to the files in the `data/` directory of the repository and assume that Julia is started from the repository root.





# The DIMACS .min, .mdfp, and .qfp Data Formats

`DiFloT.jl` uses a structured text standard based on the classic DIMACS minimum-cost flow format (`.min`) to natively capture discrete-time dynamic flow problems. The format is separated by file extension to distinguish between the two problem classes.

## File Structure Overview

A standard file consists of three types of lines:
* **Comment Line (`c`)**: Optional comments.
* **Problem Line (`p`)**: Defines the problem type and dimensions.
* **Node Line (`n`)**: Defines source (`1`) and sink (`-1`).
* **Arc Line (`a`)**: Defines the arcs `(tail, head, lower_bound, capacity, transit_time)`.

## 1. The Base Format (`.min`)
The `.min` format defines the static topology of the network.
```text
c This is a standard DIMACS .min instance
p min 3 3
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

## 2. The Maximum Dynamic Flow Format (.mdfp)

Extends .min by appending the time horizon `T` to the problem line.

```text
c This is an MDFP instance
p MDFP 3 3 10
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

The `p` line format is: `p MDFP <num_nodes> <num_arcs> <time_horizon_T>`.

### 3. The Quickest Flow Format (.qfp)

Extends `.min` by appending the target flow value `F` to the problem line.

```text
c This is a QFP instance
p QFP 3 3 20
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

The `p` line format is: `p QFP <num_nodes> <num_arcs> <target_flow_F>`.
