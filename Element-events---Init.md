# Element event:Init <img src="images/shared_16.svg" width="32" /> 

## Description:
Called right after the entity creation, this event is used to initialize the element and its variables.  

## Parameters:
1. `self`: Initializing entity.

## Remarks:
1. This event is guaranteed to be the first to be triggered.

## Example code:

```lua
entity:On("Init", function (self)
	self.Variable = 42
end)
```
