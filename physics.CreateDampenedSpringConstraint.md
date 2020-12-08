# [API:](API) physics.CreateDampenedSpringConstraint <img src="images/shared_16.svg" width="32" /> 

## Description:
Creates a spring constraint between two entities.

## Prototype:
`physics.CreateDampenedSpringConstraint`(first: `Entity`, second: `Entity`, firstAnchor: `vec2`, secondAnchor: `vec2`, restLength: `number`, stiffness: `number`, damping: `number`) -> constraint: `DampedSpringConstraint`

## Parameters:
1. `first`: First entity of the constraint.
2. `second`: Second entity of the constraint.
3. `firstAnchor`: First entity position offset to attach the constraint to.
4. `secondAnchor`: Second entity position offset to attach the constraint to.
5. `restLength`: The distance the springs want to be.
6. `stiffness`: Spring constant (see [Young's modulus](http://en.wikipedia.org/wiki/Young's_modulus)).
7. `damping`: How soft to make the damping of the spring.

## Returns:
1. `constraint`: The newly created constraint.
