# End-to-End Workflows

The repository includes demo scripts and datasets in the `data/` and `examples/` directories. This page highlights the primary workflows.

The following examples assume that Julia is started from the repository root.

## Workflow 1: From File (Auto-detect parameters)

DiFloT.jl reads the source `s` and sink `t` from the node records and the time-horizon `T` or demand `F` from the problem line.

```julia
using DiFloT

# Loads the problem and automatically extracts s, t, and T from the file
res = solve_max_dynamic_flow_from_file("data/network.mdfp")

# Loads the problem and automatically extracts s, t, and F from the file
res_qf = solve_quickest_flow_from_file("data/network.qfp")
```

## Workflow 2: Specify or Override the Parameters

If you load a `.min` file (and interpret the costs as transit times) or want to override the values in the file, specify `T` or `F` explicitly:

```julia
using DiFloT

# Overrides the time horizon in the .mdfp file with T=50
res = solve_max_dynamic_flow_from_file("data/network.mdfp"; s=1, t=3, T=50)

# Solves a .min file by providing T manually
res_min = solve_max_dynamic_flow_from_file("data/network.min"; s=1, t=3, T=20)
```

## Workflow 3: In-Memory Generation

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

## Workflow 4: Evaluate the Value Function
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