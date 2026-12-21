# DiFloT.jl

[![CI](https://github.com/FelixBroesamle/DiFloT.jl/actions/workflows/CI.yml/badge.svg)](https://github.com/FelixBroesamle/DiFloT.jl/actions/workflows/CI.yml)
[![codecov](https://codecov.io/gh/FelixBroesamle/DiFloT.jl/branch/main/graph/badge.svg)](https://codecov.io/gh/FelixBroesamle/DiFloT.jl)
[![Documentation](https://img.shields.io/badge/docs-stable-blue.svg)](https://felixbroesamle.github.io/DiFloT.jl/stable/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Julia Version](https://img.shields.io/badge/julia-1.10%2B-blue)](https://julialang.org/)

**A high-performance Julia solver for the Maximum Dynamic Flow Problem (MDFP) and the Quickest Flow Problem (QFP) in discrete time.**

**DiFloT.jl** (**Di**screte **Flo**ws over **T**ime) is an open-source Julia package for solving dynamic network flow problems in discrete time. It provides a unified interface to solution approaches for the MDFP and the QFP, integrating both specialized network flow algorithms and general-purpose linear programming (LP) solvers.

DiFloT.jl is designed for researchers in operations research, network optimization, and mathematical programming, as well as for researchers and practitioners in application areas such as emergency evacuation, logistics and supply chain management, and data transmission.

The **MDFP** determines the maximum amount of flow that can be delivered from a source to a sink by time `T`.
Conversely, the **QFP** determines the minimum time-horizon required to deliver a prescribed demand `F`.

[Quick Start](#quick-start) · [Solution Methods](#solution-methods) · [File Formats](#file-formats) · [Path Decomposition](#path-decomposition) · [Documentation](https://felixbroesamle.github.io/DiFloT.jl/stable/)

## Key Features

- **Maximum Dynamic Flow Problem (MDFP)**:
    - Ford–Fulkerson algorithm (`"FF"`).
    - Time-expanded network approach (`"TE"`).

- **Quickest Flow Problem (QFP)**:
    - Standard binary search (`"BS"`).
    - Improved binary search (`"IBS"`).
    - Interpolation search (`"INT"`).
    - Safeguarded interpolation search (`"INT-SG"`).
    - Newton-type search (`"NEWT"`).
    - Lin–Jaillet LP-based approach (`"LP"`).

- **Solver backends:** HiGHS and GraphsFlows.jl by default,
  with optional support for Google OR-Tools and Gurobi.

- **Network representation:** Directed networks with parallel arcs and nonnegative integer capacities and transit times.

- **Compact flow representation:** Path decomposition of the underlying static flow and construction of temporally repeated flows.

- **File formats.** DiFloT.jl extends the DIMACS `.min` format to the MDFP (`.mdfp`) and the QFP (`.qfp`).

DiFloT.jl considers single-source, single-sink, single-commodity networks with time-independent capacities and transit times and zero arc lower bounds.
Time starts at zero. The time-horizon `T` is a nonnegative integer and the demand `F` is a positive integer.

## Installation

### Standard Installation
DiFloT.jl requires Julia 1.10 or later and is registered in the Julia General registry.

1. Install DiFloT.jl.

```julia
using Pkg
Pkg.add("DiFloT")
```

2. Load the package.

```julia
using DiFloT
```

The default installation uses HiGHS and GraphsFlows.jl.
No Python installation or commercial solver license is required.

You can proceed directly to the [Quick Start](#quick-start).

### Optional OR-Tools Support

Google OR-Tools provides specialized combinatorial algorithms for maximum flows and minimum-cost circulations.
The use of Google OR-Tools is strongly recommended for maximum-flow and minimum-cost circulation computations.

To avoid native-library conflicts between OR-Tools and HiGHS, DiFloT.jl runs OR-Tools in a separate Python process.

The required Python environment can be managed by CondaPkg.jl without requiring a manual Python installation.

To enable OR-Tools:

1. Install CondaPkg.jl in your Julia environment.

```julia
using Pkg
Pkg.add("CondaPkg")
```

2. Use CondaPkg.jl to set up Python, NumPy, and OR-Tools and start the worker.

```julia
using DiFloT, CondaPkg

CondaPkg.resolve()
ENV["DIFLOT_PYTHON"] = CondaPkg.which("python")

CondaPkg.withenv() do
    start_ortools!()
end
```

DiFloT.jl starts the worker on the first request unless it is already running.
The worker is reused across successive optimization calls and can be stopped manually with `stop_ortools!()`.

Use `solver="ORTools"` for integer-horizon minimum-cost circulations and `max_flow_solver="ORTools"` for maximum flows.

OR-Tools supports the Ford–Fulkerson algorithm (`"FF"`), the time-expanded network approach (`"TE"`), and the
integer-valued parametric search methods (`"BS"`, `"IBS"`, `"INT"`, and `"INT-SG"`).

Newton-type search (`"NEWT"`) and the Lin–Jaillet LP-based approach (`"LP"`) require HiGHS or Gurobi.
For `"LP"`, OR-Tools can also be used for discrete solution recovery via `mccp_solver="ORTools"`.

### Optional Gurobi Support

Users with a valid Gurobi license can enable the Gurobi extension in two steps:

1. Install and load Gurobi.jl alongside DiFloT.jl.

```julia
using Pkg
Pkg.add("Gurobi")

using DiFloT, Gurobi
```

2. Select Gurobi via `solver="Gurobi"`.


### Building from Source

```bash
git clone https://github.com/FelixBroesamle/DiFloT.jl.git
cd DiFloT.jl
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

The instructions for enabling optional solver backends also apply when working in the activated local project.

### Verifying the Installation

Run the test suite from the repository root.

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

To additionally test the OR-Tools integration, start Julia with `julia --project=.` from the repository root.

```julia
using Pkg, CondaPkg

CondaPkg.resolve()

ENV["DIFLOT_PYTHON"] = CondaPkg.which("python")
ENV["DIFLOT_TEST_ORTOOLS"] = "true"

CondaPkg.withenv() do
    Pkg.test("DiFloT")
end
```

## Quick Start

```julia
using DiFloT

# 1. Define a network via arrays
starts = [1, 1, 2, 3]
ends   = [2, 3, 4, 4]
caps   = [10, 5, 10, 10]
tts    = [1, 2, 1, 1]

net = NetworkInstance(starts, ends, caps, tts; source=1, sink=4)

# 2. Solve the MDFP (T = 10)
mdf = solve_max_dynamic_flow(net, 1, 4, 10; method="FF")

println("Maximum dynamic flow: ", mdf.value)   # 130.0

# 3. Solve the QFP (F = 20)
qf = solve_quickest_flow(net, 1, 4, 20; method="IBS")

println("Minimum time-horizon: ", qf.time_T)   # 3.0
println("MCCP oracle calls: ", qf.mccp_calls)
```

## Solution Methods

### Maximum Dynamic Flow Problem

| Method | Description |
|--------|-------------|
| `"FF"` | Ford–Fulkerson algorithm |
| `"TE"` | Time-expanded network approach |

### Quickest Flow Problem

| Method | Description |
|--------|-------------|
| `"BS"` | Standard binary search |
| `"IBS"` | Improved binary search |
| `"INT"` | Interpolation search |
| `"INT-SG"` | Safeguarded interpolation search |
| `"NEWT"` | Newton-type search |
| `"LP"` | Lin–Jaillet LP-based approach |

The default methods are `"FF"` for the MDFP and `"IBS"` for the QFP.

## Solver Configuration

DiFloT.jl uses JuMP.jl to formulate the minimum-cost circulation problem (MCCP) and the Lin–Jaillet LP.
HiGHS with primal simplex is the default LP backend for `solve_max_dynamic_flow` and `solve_quickest_flow`.

The following example illustrates how to select the solution method, optimization backend, and simplex strategy.

```julia
using DiFloT

net = NetworkInstance([1, 2], [2, 3], [10, 10], [1, 1]; source=1, sink=3)

# Ford–Fulkerson with HiGHS dual simplex
mdf = solve_max_dynamic_flow(
    net, 1, 3, 10;
    method="FF",
    solver="HiGHS",
    solver_method="dual",
    with_paths=false
)

# Safeguarded interpolation with HiGHS primal simplex
qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="INT-SG",
    solver="HiGHS",
    solver_method="primal",
    with_paths=false
)

println("Maximum dynamic flow: ", mdf.value)  # 90.0
println("Minimum time-horizon: ", qf.time_T)  # 6.0
```

### Selected Keyword Arguments

| Argument | Description |
|----------|-------------|
| `method` | Solution method for the MDFP or QFP. |
| `solver` | Primary optimization backend. |
| `solver_method` | Simplex strategy for LP-based backends, e.g., `"primal"` or `"dual"`. |
| `max_flow_solver` | Maximum-flow backend (`"GraphsFlows"` or `"ORTools"`). |
| `with_paths` | Enable or disable path decomposition. |
| `verify` | Additionally check the preceding time-horizon for the QFP, if required. |
| `mccp_solver` | MCCP backend for discrete recovery in the LP-based approach. |

When using HiGHS or Gurobi for parametric search, DiFloT.jl reuses the JuMP model across successive MCCP evaluations.
Only the objective coefficient of the return arc changes. This permits simplex reoptimization, with basis reuse depending on the solver.
The OR-Tools backend constructs a new model for each uncached evaluation.


### Solution Information

The result types `MDFResult` and `QFResult` provide access to the solution status, objective value, and available flow information.

| Problem | Method | Objective value | Static arc flows | Path decomposition |
|---------|--------|-----------------|------------------|--------------------|
| MDFP | `"FF"` | `mdf.value` | `mdf.flows` | `mdf.paths` by default |
| MDFP | `"TE"` | `mdf.value` | — | — |
| QFP | All methods | `qf.time_T` | `qf.static_flow` | `qf.paths` if `with_paths=true` |

For the QFP, three additional fields provide information on the solution process.

- `mccp_calls`: Number of MCCP oracle calls, including initialization and any additional verification solves.
- `lp_calls`: Number of Lin–Jaillet LP solves.
- `safeguard_activations`: Number of safeguard activations in safeguarded interpolation search.

## File Formats

DiFloT.jl supports a DIMACS-style representation of dynamic network flow instances. The classical DIMACS minimum-cost flow format (`.min`) is extended by two problem-specific formats.

| Extension | Description | Problem line |
|-----------|-------------|--------------|
| `.min` | Base network | `p min <n> <m>` |
| `.mdfp` | Maximum Dynamic Flow Problem | `p MDFP <n> <m> <T>` |
| `.qfp` | Quickest Flow Problem | `p QFP <n> <m> <F>` |

Here, `n` and `m` denote the number of nodes and arcs, respectively. The parameter `T` denotes the time-horizon, and `F` denotes the prescribed demand.

The signs of the node values identify the source (positive) and the sink (negative).
Each arc record specifies the tail, head, lower bound, capacity, and transit time, in this order.
The transit time replaces the cost in the original DIMACS `.min` format.

### MDFP Instance (`data/network.mdfp`)

```text
p MDFP 3 3 7
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

### QFP Instance (`data/network.qfp`)

```text
p QFP 3 3 42
n 1 1
n 3 -1
a 1 2 0 10 1
a 2 3 0 10 1
a 1 3 0 5 3
```

Both instances describe the same underlying network. The node and arc records are identical.


## Path Decomposition

For the Ford–Fulkerson algorithm and the QFP solution methods, DiFloT.jl supports the representation of temporally repeated flows through a path decomposition.

Each path is represented by a sequence of arc indices and a corresponding static flow rate. Arc indices refer to the original ordering of the arcs, allowing parallel arcs to be distinguished.

Consider the following network with two parallel arcs connecting nodes 1 and 2 with different capacities and transit times.

```julia
using DiFloT

starts = [1, 1, 2, 1]
ends   = [2, 2, 3, 3]
caps   = [2, 4, 5, 2]
tts    = [1, 3, 1, 5]

net = NetworkInstance(starts, ends, caps, tts; source=1, sink=3)

T = 4

mdf = solve_max_dynamic_flow(
    net, 1, 3, T;
    method="FF",
    with_paths=true
)

for (P, rate) in mdf.paths
    transit_time = sum(net.arcs[a].transit_time for a in P)
    departures = 0:(T - transit_time)
    amount = rate * length(departures)

    println("Arc indices: ", P)
    println("Flow rate: ", rate)
    println("Transit time: ", transit_time)
    println("Departure times: ", departures)
    println("Delivered amount: ", amount)
end
```

For this example, the maximum dynamic flow value is `9.0`.

| Arc indices | Flow rate | Transit time | Departure times | Delivered amount |
|-------------|-----------|--------------|-----------------|------------------|
| `[1, 3]` | 2 | 2 | 0, 1, 2 | 6 |
| `[2, 3]` | 3 | 4 | 0 | 3 |

In general, a path $P$ with transit time $\tau(P)$ and flow rate $\delta_P$ delivers

$$
\delta_P \max\{0,T+1-\tau(P)\}
$$

units by time $T$. The compact representation avoids storing the flow on every arc at every time point.

For the QFP, the returned flow corresponds to a maximum dynamic flow at the minimum feasible time-horizon. Its total value may exceed the prescribed demand.

Path decomposition can be disabled using `with_paths=false` when only the objective value or algorithm-specific information is required.


## End-to-End Optimization Workflows

Run the following examples from the repository root.

### Workflow 1: From File (Auto-detect parameters)

DiFloT.jl reads the source `s` and sink `t` from the node records and the time-horizon `T` or demand `F` from the problem line.

```julia
using DiFloT

# Loads the problem and automatically extracts s, t, and T from the file
res = solve_max_dynamic_flow_from_file("data/network.mdfp")

# Loads the problem and automatically extracts s, t, and F from the file
res_qf = solve_quickest_flow_from_file("data/network.qfp")
```

### Workflow 2: Specify or Override the Parameters

If you load a `.min` file (and interpret the costs as transit times) or want to override the values in the file, specify `T` or `F` explicitly:

```julia
using DiFloT

# Overrides the time horizon in the .mdfp file with T=50
res = solve_max_dynamic_flow_from_file("data/network.mdfp"; s=1, t=3, T=50)

# Solves a .min file by providing T manually
res_min = solve_max_dynamic_flow_from_file("data/network.min"; s=1, t=3, T=20)
```

### Workflow 3: In-Memory Generation

For integration into larger workflows, you can build a `NetworkInstance` directly from arrays and pass it to the solver.

```julia
using DiFloT

# Define a network directly via arrays (Tail, Head, Capacity, Transit Time)
starts = [1, 1, 2, 3]
ends   = [2, 3, 4, 4]
caps   = [10, 5, 10, 10]
tts    = [1, 2, 1, 1]

# 1. Build the NetworkInstance
net = NetworkInstance(starts, ends, caps, tts; source=1, sink=4)

# 2. Solve MDFP (T=10)
mdf = solve_max_dynamic_flow(net, 1, 4, 10; method="FF")

# 3. Solve QFP (F=20)
qf = solve_quickest_flow(net, 1, 4, 20; method="IBS")
```

### Workflow 4: Evaluate the Value Function
Let $v(T)$ denote the maximum amount of flow that can reach the sink by time $T$.
To evaluate $v(T)$ for different time-horizons, load the network once and reuse the same `NetworkInstance`.

```julia
using DiFloT

net = parse_min("data/network.min")
s, t = net.source, net.sink

println(" T | v(T)")
for T in 0:7
    r = solve_max_dynamic_flow(net, s, t, T; with_paths=false)
    println(lpad(T, 2), " | ", lpad(Int(r.value), 4))
end
```

```text
 T | v(T)
 0 |    0
 1 |    0
 2 |   10
 3 |   25
 4 |   40
 5 |   55
 6 |   70
 7 |   85
```

The QFP seeks the smallest integer time-horizon $T$ for which $v(T) \geq F$.
For $F=42$, we obtain $v(4)=40<42 \leq 55=v(5)$. Hence, the minimum time-horizon is 5.

## Running the Examples

The repository includes example scripts and network instances in the `examples/` and `data/` directories.

Run the following scripts from the repository root.

```bash
# Quickstart tutorial
julia --project=. examples/quickstart.jl

# Path decomposition
julia --project=. examples/path_decomposition.jl

# Generate MDFP and QFP instances
julia --project=. examples/generate_instances.jl
```

Both benchmark scripts use OR-Tools. Start Julia with `julia --project=.`, follow the [OR-Tools setup](#optional-or-tools-support), and run the benchmarks in the same session.

1. Run the MDFP benchmark.

   ```julia
   include("examples/benchmark_mdfp.jl")
   ```

2. Run the QFP benchmark.

   ```julia
   include("examples/benchmark_qfp.jl")
   ```

## Citing

If you use `DiFloT.jl` in your research, please cite the software repository.

A companion scientific publication is in preparation.

## Resources

- Documentation: [https://FelixBroesamle.github.io/DiFloT.jl/](https://FelixBroesamle.github.io/DiFloT.jl/).
- Package: [https://github.com/FelixBroesamle/DiFloT.jl](https://github.com/FelixBroesamle/DiFloT.jl).

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

