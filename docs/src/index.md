# DiFloT.jl

**A high-performance Julia solver for the Maximum Dynamic Flow Problem (MDFP) and the Quickest Flow Problem (QFP) in Discrete Time.**

**DiFloT.jl** (**Di**screte **Flo**ws over **T**ime) provides efficient, state-of-the-art algorithms for solving dynamic
network flow problems in discrete time.

It is designed for researchers in operations research, network optimization, and mathematical programming, as well
as for researchers and practitioners in application areas such as evacuation planning, supply chain optimization,
and data transmission.

## Key Features

- **Maximum Dynamic Flow Problem (MDFP)**:
    - The Ford-Fulkerson Algorithm (`"FF"`).
    - Solving the Problem on the time-expanded network (`"TE"`).
- **Quickest Flow Problem (QFP)**:
    - Standard binary search (`"BS"`).
    - Improved binary search (`"IBS"`).
    - Interpolation search (`"INT"`).
    - Safeguarded Interpolation search (`"INT-SG"`).
    - Newton search (`"NEWT"`).
    - Lin-Jaillet LP formulation (`"LP"`).
- **Solver backends:** HiGHS and GraphsFlows by default,
  with optional OR-Tools and Gurobi support.
- **Network representation:** Directed networks with
  parallel arcs and nonnegative integer transit times.
- **DIMACS Compatible**: Parses `.min` networks and introduces `.mdfp` and `.qfp` formats to standardize dynamic flow instances.


## Installation

### Standard installation
DiFloT.jl is registered in the Julia General registry and can be installed using the Julia package manager:

```julia
using Pkg
Pkg.add("DiFloT")
```

To load the package:

```julia
using DiFloT
```

The default installation uses HiGHS and GraphsFlows.
No Python installation or commercial solver license is required.


### Optional OR-Tools Support

The use of OR-Tools is strongly recommended for maximum-flow and minimum-cost circulation computations due to its generally
superior computational performance.

To avoid native-library conflicts between OR-Tools and HiGHS, DiFloT.jl runs OR-Tools in a separate Python process.

The required Python environment is managed by CondaPkg.jl, without requiring a manual Python installation.

To enable OR-Tools:

```julia
using Pkg
Pkg.add("CondaPkg")

using DiFloT, CondaPkg
CondaPkg.resolve()

ENV["DIFLOT_PYTHON"] = CondaPkg.which("python")

using DiFloT

CondaPkg.withenv() do
    start_ortools!()
end
```

The worker is reused across successive optimization calls and can be stopped manually with `stop_ortools!()`.

Use `solver="ORTools"` for minimum-cost circulation or `max_flow_solver="ORTools"` for maximum-flow computations.

OR-Tools supports the Ford–Fulkerson algorithm (`"FF"`), the time-expanded network approach (`"TE"`), and the
integer-valued parametric search methods (`"BS"`, `"IBS"`, `"INT"`, and `"INT-SG"`).

Newton-type search (`"NEWT"`) and the LP-based approach (`"LP"`) require HiGHS or Gurobi as the optimization backend.


### Optional Gurobi Support

Users with a Gurobi license can install and load Gurobi:

```julia
using Pkg
Pkg.add("Gurobi")

using DiFloT, Gurobi
```

Gurobi can then be selected via `solver="Gurobi"`.


### Building from Source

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

# 1. Define a network directly via arrays
starts = [1, 1, 2, 3]
ends   = [2, 3, 4, 4]
caps   = [10, 5, 10, 10]
tts    = [1, 2, 1, 1]
net = NetworkInstance(starts, ends, caps, tts)

# 2. Solve Maximum Dynamic Flow (MDFP) with time horizon T=10
mdf = solve_max_dynamic_flow(net, 1, 4, 10; method="FF")
println("Max Flow (MDFP) at T=10: ", mdf.value)

# 3. Solve Quickest Flow Problem (QFP) for target flow F=20
qf = solve_quickest_flow(net, 1, 4, 20; method="IBS")
println("Quickest Time (QFP) for F=20: ", qf.time_T)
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
and `"INT-SG"` for the QFP.


