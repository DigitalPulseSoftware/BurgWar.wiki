# Element event:Death <img src="images/shared_16.svg" width="32" /> 

## Description: 
Called whenever this element is about to die (after its health fell to zero).  

## Parameters:
1. `self`: Triggered entity.
2. <img src="images/server_16.svg" width="16" /> `attacker`: The entity that caused the damage.

## Remarks: 
1. The [HealthUpdate](Element-events---HealthUpdate) event is always triggered before this event, and the [Died](Element-events---Died) event is always triggered after this event.
2. This event is only called for entities with life.
3. <img src="images/server_16.svg" width="16" /> This is the last event in which you can prevent the entity to die by updating its health.
4. <img src="images/client_16.svg" width="16" /> The HealthUpdate => Death => Die event chain is only triggered if the entity death has been validated by the server. This means that if you resurrect the entity in the Death event server-side, only a HealthUpdate event will be generated client-side.

## Example code:

```lua
entity:On("Death", function (self)
	print("I'm dying")
end)
```
