# Element event:Init

**Side:** Server | Client  

**Description:** Called right after the entity creation, this event is used to initialize the element and its variables.  

**Parameters:**
1. `self`: Initializing entity.

**Remarks:** 
1. This event is guaranteed to be the first to be triggered.

**Example code**:

```lua
entity:On("Init", function (self)
	self.Variable = 42
end)
```
