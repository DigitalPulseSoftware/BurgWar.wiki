# Element event:HealthUpdate <img src="images/shared_16.svg" width="32" /> 

## Description:
Called whenever this element health changes (whether it be damage or health).

## Parameters:
1. `self`: Triggered entity.
2. `newHealth`: The new health value.
2. <img src="images/server_16.svg" width="16" /> `dealer`: The entity that caused the health change.

## Remarks: 
1. This event is triggered before the health is applied to the entity, thus you can retrieve the current health by using `self:GetHealth()`.
2. Killing an entity with `Element:Kill()` will always trigger a health update with zero as the new health value.
3. If `newHealth` is zero then the death event chain ([Death](Element-events---Death) => [Died](Element-events---Died) => [Destroyed](Element-events---Destroyed)) will be triggered right after it returns.
4. This event is only called for entities with life.

## Example code:

```lua
entity:On("HealthUpdate", function (self, newHealth, dealer)
	print("I'm dead")
end)
```
