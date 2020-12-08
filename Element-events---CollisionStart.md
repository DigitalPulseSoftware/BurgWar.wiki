# Element event:CollisionStart <img src="images/shared_16.svg" width="32" /> 

## Description:
Called whenever this element collides with another one.  

## Returns:
`false` to prevent the collision, `true` to let the collision go on.

## Return combination:
&&

## Parameters:
1. `self`: Triggered entity.
2. `other`: Triggering entity.


## Remarks:
`EnableCollisionCallbacks` must have been called on the entity for this event to trigger.

## Example code:

```lua
entity:On("Init", function (self)
	self:EnableCollisionCallbacks(true)
end)

entity:On("CollisionStart", function (self, other)
	print("I collided with " .. tostring(other))
	return true
end)
```
