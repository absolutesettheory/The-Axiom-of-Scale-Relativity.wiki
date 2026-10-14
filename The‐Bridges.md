# The Bridge Mechanisms

The framework utilizes three primary topological bridges to govern how states, energy, and information move across partitions while maintaining the absolute zero-sum ledger invariant (`SUM OF ALL NUMBERS = 0`).

## 1.  The Decomposition Bridge (`decompose_bridge`)
Recursively maps a macro-state across the `BOUNDARY_LINE` into nested micro-components with opposing balancing potentials.
```python
cosmos.decompose_bridge(macro_value=42.0, resolution_steps=3)

## 2.  The Transformation Bridge ('transform_state')
Phase-shifts the state across the 'BOUNDARY_LINE' with a scale transformation factor logging flux on the boundary ledger.
```python
cosmos.transform_state(value=5.0, scale_factor=1.5, direction="inside_to_outside")

## 3.  The Composition Bridge ('compose_bridge')
Aggregates distributed states back into the target horizonal partition (INSIDE OR OUTSIDE)
```python
cosmos.compose_bridge(micro_cluster=[10.0, 5.0, 15.0], target_partition="inside")