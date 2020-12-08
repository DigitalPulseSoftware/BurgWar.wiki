# Element event:Destroyed <img src="images/shared_16.svg" width="32" /> 

## Description:
Called whenever this element is about to get removed from the match.

## Parameters:
1. `self`: Triggered entity.

## Remarks: 
1. As this event doesn't return anything, it's possible to bind an async callback on it. However one must be careful when doing so, as the entity will no longer exists on the very next tick.

## Example code:

```lua
entity:On("Destroyed", function (self)
	print("I will no longer exist next tick!")
end)
```
