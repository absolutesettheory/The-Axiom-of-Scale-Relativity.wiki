# The Bridge Mechanisms

The framework utilizes three primary topological bridges to govern how states, energy, and information move across partitions while maintaining the absolute zero-sum ledger invariant (`SUM OF ALL NUMBERS = 0`).

## 1. The Decomposition Bridge (`decompose_bridge`)
Recursively maps a macro-state across the `BOUNDARY_LINE` into nested micro-components with opposing balancing potentials.
```python
cosmos.decompose_bridge(macro_value=42.0, resolution_steps=3)

def decompose_bridge(self, macro_value: float, resolution_steps: int = 3) -> list:
    """
    Recursively maps a macro-state across the BOUNDARY_LINE into nested 
    micro-components while enforcing zero-sum balance.
    """
    if resolution_steps <= 0:
        return [macro_value, -macro_value]
    
    step_val = macro_value / resolution_steps
    micro_cluster = []
    
    for _ in range(resolution_steps):
        micro_cluster.append(step_val)
        # Inject opposing potential to preserve zero-sum invariant across the boundary
        micro_cluster.append(-step_val)
        
    self.boundary_line.append(macro_value)
    return micro_cluster