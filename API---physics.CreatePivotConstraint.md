# [API:](API) physics.CreatePivotConstraint <img src="images/shared_16.svg" width="32" /> 

## Description:
Creates a pivot constraint between two entities.

## Prototype:
`physics.CreatePivotConstraint`(first: `entity`, second: `entity`, firstAnchor: `vec2`, secondAnchor: `vec2`) -> constraint: `PivotConstraint`

## Parameters:
1. `first`: First entity of the constraint.
2. `second`: Second entity of the constraint.
3. `firstAnchor`: First entity position offset to attach the constraint to.
4. `secondAnchor`: Second entity position offset to attach the constraint to.

## Returns:
1. `constraint`: The newly created constraint.
