# API Reference

This section provides an overview of the public interface of DiFloT.jl. The documentation is automatically generated from the source code docstrings.

| Task | Functions |
|------|-----------|
| Read and write instances | `parse_min`, `save_min` |
| Solve the MDFP | `solve_max_dynamic_flow`, `solve_max_dynamic_flow_from_file` |
| Solve the QFP | `solve_quickest_flow`, `solve_quickest_flow_from_file` |

## Types

```@autodocs
Modules = [DiFloT]
Order = [:type]
Private = false
```

## Functions

```@autodocs
Modules = [DiFloT]
Order = [:function, :macro]
Private = false
```

## Constants

```@autodocs
Modules = [DiFloT]
Order = [:constant]
Private = false
```

## Internal API

The following types and functions are intended for developers and researchers interested in extending DiFloT.jl or studying its algorithms.

### Internal Types

```@autodocs
Modules = [DiFloT]
Order = [:type]
Public = false
```

### Internal Functions

```@autodocs
Modules = [DiFloT]
Order = [:function, :macro]
Public = false
```