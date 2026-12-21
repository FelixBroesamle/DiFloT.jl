# DiFloT.jl

**A high-performance Julia solver for the Maximum Dynamic Flow Problem (MDFP) and the Quickest Flow Problem (QFP) in discrete time.**

**DiFloT.jl** (**Di**screte **Flo**ws over **T**ime) is an open-source Julia package for solving dynamic network flow problems in discrete time. It provides a unified interface to solution approaches for the MDFP and the QFP, integrating both specialized network flow algorithms and general-purpose linear programming (LP) solvers.

DiFloT.jl is designed for researchers in operations research, network optimization, and mathematical programming, as well as for researchers and practitioners in application areas such as emergency evacuation, logistics and supply chain management, and data transmission.

The **MDFP** determines the maximum amount of flow that can be delivered from a source to a sink by time `T`.
Conversely, the **QFP** determines the minimum time-horizon required to deliver a prescribed demand `F`.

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

DiFloT.jl requires Julia 1.10 or later and is registered in the Julia General registry.
Install the package using the Julia package manager.

```julia
using Pkg
Pkg.add("DiFloT")
```

The default installation uses HiGHS and GraphsFlows.jl.
No Python installation or commercial solver license is required.
For Google OR-Tools and Gurobi, see [Optimization Backends](backends.md).



## Building from Source

```bash
git clone https://github.com/FelixBroesamle/DiFloT.jl.git
cd DiFloT.jl
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

The instructions for enabling optional solver backends also apply when working in the activated local project.

### Verifying the Installation

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

To additionally test the OR-Tools integration:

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

The default methods are `"FF"` for the MDFP
and `"IBS"` for the QFP.

## Solution Information

The result types `MDFResult` and `QFResult` provide access to the solution status, objective value, and available flow information.

| Problem | Method | Objective value | Static arc flows | Path decomposition |
|---------|--------|-----------------|------------------|--------------------|
| MDFP | `"FF"` | `mdf.value` | `mdf.flows` | `mdf.paths` by default |
| MDFP | `"TE"` | `mdf.value` | — | — |
| QFP | All methods | `qf.time_T` | `qf.static_flow` | `qf.paths` if `with_paths=true` |

For the QFP, three additional fields provide information on the solution process.

- `mccp_calls`: Number of minimum-cost circulation problem (MCCP) oracle calls, including initialization and any additional verification solves.
- `lp_calls`: Number of Lin–Jaillet LP solves.
- `safeguard_activations`: Number of safeguard activations in safeguarded interpolation search.

## Further Reading

- [File Formats](format.md) – Network representation and the DIMACS-based `.min`, `.mdfp`, and `.qfp` formats.
- [End-to-End Workflows](workflows.md) – Practical examples for solving the MDFP and the QFP.
- [Optimization Backends](backends.md) – Solver configuration and integration of HiGHS, Google OR-Tools, and Gurobi.
- [API Reference](api.md) – Documentation of the public interface and internal implementation.

## Citing

If you use `DiFloT.jl` in your research, please cite the software repository.

A companion scientific publication is in preparation.
