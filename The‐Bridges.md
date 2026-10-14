# The Bridge Mechanisms

The framework utilizes three primary topological bridges to govern how states, energy, and information move across partitions while maintaining the absolute zero-sum ledger invariant (`SUM OF ALL NUMBERS = 0`).

## 1. The Decomposition Bridge (`decompose_bridge`)
Recursively maps a macro-state across the `BOUNDARY_LINE` into nested micro-components with opposing balancing potentials.
```python
cosmos.decompose_bridge(macro_value=42.0, resolution_steps=3)