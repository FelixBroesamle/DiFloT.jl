# Optimization Backends

DiFloT.jl separates the dynamic network flow algorithms from the optimization software used to solve the underlying static optimization problems.

Depending on the selected solution method, these include shortest path problems, maximum flow problems, minimum-cost circulation problems (MCCPs), and general linear programs (LPs).

## Supported Backends

| Software | Functionality | Availability |
|----------|---------------|--------------|
| Graphs.jl | Shortest paths | Default |
| GraphsFlows.jl | Maximum flows | Default |
| HiGHS | MCCPs and general LPs | Default |
| Google OR-Tools | Maximum flows and integer MCCPs | Optional |
| Gurobi | MCCPs and general LPs | Optional |

The default installation requires neither Python nor a commercial solver license.

## Backend Compatibility

| Method | HiGHS | Gurobi | OR-Tools | GraphsFlows |
|--------|-------|--------|----------|-------------|
| `"FF"` | MCCP | MCCP | MCCP | — |
| `"TE"` | — | — | Maximum flow | Maximum flow |
| `"BS"` | MCCP | MCCP | MCCP | — |
| `"IBS"` | MCCP | MCCP | MCCP | — |
| `"INT"` | MCCP | MCCP | MCCP | — |
| `"INT-SG"` | MCCP | MCCP | MCCP | — |
| `"NEWT"` | MCCP | MCCP | — | — |
| `"LP"` | LP and MCCP | LP and MCCP | MCCP recovery | — |

The five parametric QFP methods additionally support GraphsFlows and OR-Tools for static maximum-flow computations during initialization.

## HiGHS

HiGHS is the default LP solver and is installed automatically as a dependency of DiFloT.jl.

Both primal and dual simplex are supported.

```julia
using DiFloT

net = NetworkInstance(
    [1, 2], [2, 3], [10, 10], [1, 1];
    source=1, sink=3
)

qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="INT-SG",
    solver="HiGHS",
    solver_method="primal"
)
```

For the parametric search methods, successive MCCPs differ only in the objective coefficient of the return arc. Consequently, the underlying JuMP model is constructed once and subsequently updated in place.

Since the previous basis remains primal feasible, this implementation enables simplex reoptimization. Actual basis reuse depends on the optimization backend.

## Google OR-Tools

Google OR-Tools provides specialized combinatorial algorithms for maximum-flow and minimum-cost circulation computations.

DiFloT.jl integrates OR-Tools through a separate, persistent Python process to avoid native-library conflicts with HiGHS.

### Installation using CondaPkg.jl

```julia
using Pkg
Pkg.add("CondaPkg")

using DiFloT, CondaPkg

CondaPkg.resolve()

ENV["DIFLOT_PYTHON"] = CondaPkg.which("python")

CondaPkg.withenv() do
    start_ortools!()
end
```

### Using an Existing Python Environment

Alternatively, install the required Python packages in an existing Python environment.

```bash
python -m pip install ortools numpy
```

Specify the corresponding Python interpreter before starting the worker.

```julia
using DiFloT

ENV["DIFLOT_PYTHON"] = "/path/to/python"

start_ortools!()
```

On Windows, a raw string can be used to specify the interpreter path.

```julia
ENV["DIFLOT_PYTHON"] = raw"C:\path\to\python.exe"
```

The OR-Tools interface requires a 64-bit little-endian Julia process.

### Selecting OR-Tools

```julia
using DiFloT

net = NetworkInstance(
    [1, 2], [2, 3], [10, 10], [1, 1];
    source=1, sink=3
)

mdf = solve_max_dynamic_flow(
    net, 1, 3, 10;
    method="FF",
    solver="ORTools"
)

qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="INT-SG",
    solver="ORTools",
    max_flow_solver="ORTools"
)
```

### Worker Management

The Python worker is started automatically on the first request and reused across successive optimization calls.

The worker constructs a new OR-Tools optimization model for each uncached MCCP evaluation.

The functions `start_ortools!` and `stop_ortools!` additionally allow explicit control of the worker.

```julia
version = start_ortools!()

println(version)

stop_ortools!()
```

A subsequent request starts a new worker automatically.

To change the Python interpreter, stop the existing worker before modifying `DIFLOT_PYTHON`.

### Supported Methods

The OR-Tools MCCP backend requires integer objective coefficients. Consequently, it supports the Ford–Fulkerson algorithm and the integer-valued parametric search methods.

Newton-type search requires an LP-based MCCP backend because it evaluates the value function at real-valued parameters.

## Gurobi

Users with a Gurobi license can enable the optional Gurobi package extension.

```julia
using Pkg
Pkg.add("Gurobi")

using DiFloT, Gurobi
```

Gurobi can then be selected explicitly.

```julia
net = NetworkInstance(
    [1, 2], [2, 3], [10, 10], [1, 1];
    source=1, sink=3
)

qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="NEWT",
    solver="Gurobi",
    solver_method="primal"
)
```

## Combining Optimization Backends

Different optimization backends can be selected for different subproblems.

For example, the following configuration uses HiGHS for the MCCPs and OR-Tools for the initial maximum-flow computation.

```julia
qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="INT-SG",
    solver="HiGHS",
    max_flow_solver="ORTools"
)
```

The LP-based approach additionally allows the optimization backend for discrete recovery to be selected independently.

```julia
qf = solve_quickest_flow(
    net, 1, 3, 42;
    method="LP",
    solver="HiGHS",
    solver_method="dual",
    mccp_solver="ORTools"
)
```

In this example, HiGHS solves the Lin–Jaillet LP using dual simplex, and OR-Tools solves the subsequent MCCPs.

## Numerical Considerations

DiFloT.jl assumes nonnegative integer capacities and transit times, zero lower bounds, nonnegative integer time-horizons, and positive integer demands.

For LP-based MCCP computations, numerical arc flows are rounded subject to an integrality tolerance. For integer time-horizons, the objective value is subsequently reconstructed using integer arithmetic.

The LP-based approach to the QFP assumes that the absolute error of the numerical LP objective value is less than one time unit.

The optional argument `verify=true` additionally checks the preceding time-horizon when required.