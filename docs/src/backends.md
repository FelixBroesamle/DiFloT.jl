# Optimization Backends

DiFloT.jl separates the dynamic network flow algorithms from the optimization software used to solve the underlying static optimization problems.
Depending on the problem and the selected solution method, these include shortest path problems, maximum flow problems, minimum-cost circulation problems (MCCPs), and general linear programs (LPs).

DiFloT.jl uses **JuMP.jl** to formulate the MCCPs and the Lin–Jaillet LP. HiGHS solves these models by default. Gurobi is optional.

## Supported Backends

| Computation | Default | Alternative |
|:------------|:--------|:------------|
| Shortest path | Graphs.jl | — |
| Maximum flow | GraphsFlows.jl | OR-Tools |
| Integer-horizon MCCP | HiGHS | Gurobi, OR-Tools |
| Real-valued MCCP or Lin–Jaillet LP | HiGHS | Gurobi |

The default installation requires neither Python nor a commercial solver license.

## Backend Compatibility

| Method | HiGHS or Gurobi | OR-Tools | GraphsFlows.jl |
|--------|-----------------|----------|----------------|
| `"FF"` | MCCP | MCCP | — |
| `"TE"` | — | Maximum flow | Maximum flow |
| `"BS"`, `"IBS"`, `"INT"`, `"INT-SG"` | MCCP | MCCP | — |
| `"NEWT"` | MCCP | — | — |
| `"LP"` | LP and MCCP | MCCP recovery | — |

The five parametric QFP methods also use GraphsFlows.jl or OR-Tools to compute a maximum static flow during initialization.
Newton-type search requires an LP-based MCCP solver because it evaluates the value function at real-valued parameters.

## HiGHS and JuMP.jl

When using HiGHS or Gurobi for parametric search, DiFloT.jl constructs the underlying JuMP model once.
Only the objective coefficient of the return arc changes between successive MCCP evaluations.
This permits simplex reoptimization. Basis reuse depends on the optimization backend.

Run the file-based examples from the repository root.
For the Ford–Fulkerson algorithm, choose the simplex strategy with `solver_method`.

```julia
using DiFloT

mdf = solve_max_dynamic_flow_from_file(
    "data/network.mdfp"; method="FF", solver="HiGHS", solver_method="dual"
)
```

The public functions `solve_max_dynamic_flow` and `solve_quickest_flow` default to primal simplex for LP solves.
For the QFP, `method="LP"` solves the Lin–Jaillet LP and then evaluates integer time-horizons using the MCCP.
The two stages can use different simplex strategies.

```julia
using DiFloT

qf = solve_quickest_flow_from_file(
    "data/network.qfp"; method="LP",
    solver="HiGHS", solver_method="dual",
    mccp_solver="HiGHS", mccp_solver_method="primal",
)
```

## Google OR-Tools

Google OR-Tools provides specialized combinatorial algorithms for maximum-flow and minimum-cost circulation computations.

DiFloT.jl runs OR-Tools in a separate Python process to avoid native-library conflicts with HiGHS. The process is reused across calls. Each new optimization request creates a fresh OR-Tools model.

### Installation using CondaPkg.jl

To set up Python, NumPy, and OR-Tools using CondaPkg.jl, run the following in your Julia environment.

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

Alternatively, install dependencies in the Python environment of your choice.

```bash
python -m pip install ortools numpy
```

Specify the corresponding Python interpreter before starting the worker.

```julia
using DiFloT

ENV["DIFLOT_PYTHON"] = "/path/to/python"

start_ortools!()
```

### Worker Management

The Python worker is started automatically on the first request and reused across successive optimization calls.

The functions `start_ortools!` and `stop_ortools!` additionally allow explicit control of the worker.

```julia
using DiFloT

version = start_ortools!()
println(version)

stop_ortools!()
```

### Selecting OR-Tools

The following example uses OR-Tools for both the initial maximum flow and the subsequent MCCPs.

```julia
using DiFloT

qf = solve_quickest_flow_from_file(
    "data/network.qfp";
    method="IBS", solver="ORTools", max_flow_solver="ORTools"
)
```

For the MDFP, select `solver="ORTools"` for the Ford–Fulkerson algorithm.
For the time-expanded network, select the maximum-flow backend directly.

```julia
using DiFloT

te = solve_max_dynamic_flow_from_file(
    "data/network.mdfp"; method="TE", max_flow_solver="ORTools"
)
```

## Combining Optimization Backends

For the parametric QFP methods, set `solver="HiGHS"` and `max_flow_solver="ORTools"` to use OR-Tools for initialization and HiGHS for the MCCPs.

For `"LP"`, HiGHS can solve the Lin–Jaillet LP and OR-Tools can solve the subsequent MCCPs.

```julia
using DiFloT

qf = solve_quickest_flow_from_file(
    "data/network.qfp"; method="LP",
    solver="HiGHS", solver_method="dual", mccp_solver="ORTools"
)
```

## Gurobi

With a valid Gurobi license, install and load Gurobi.jl to activate the DiFloT.jl extension.

```julia
using Pkg
Pkg.add("Gurobi")

using DiFloT, Gurobi

qf = solve_quickest_flow_from_file(
    "data/network.qfp"; method="NEWT", solver="Gurobi", solver_method="primal"
)
```