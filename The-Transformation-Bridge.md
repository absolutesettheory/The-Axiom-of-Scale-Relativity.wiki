def transform_state(self, value: float, scale_factor: float, direction: str = "inside_to_outside") -> float:
    """
    Phase-shifts a state across the BOUNDARY_LINE with a scale transformation 
    factor, registering the transition flux on the boundary ledger.
    """
    transformed_value = value * scale_factor
    
    # Register dual balancing flux on the boundary line
    self.boundary_line.append(value)
    self.boundary_line.append(-transformed_value)
    
    if direction == "inside_to_outside":
        self.outside_boundary.append(transformed_value)
    else:
        self.inside_boundary.append(transformed_value)
        
    return transformed_value