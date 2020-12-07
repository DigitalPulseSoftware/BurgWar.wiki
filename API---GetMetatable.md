# [API:](API) GetMetatable <img src="images/shared_16.svg" width="32" /> 

## Description:
Retrieves a global metatable, previously registered with [RegisterMetatable](API---RegisterMetatable), by its name.

## Prototype:
`GetMetatable`(name: `string`) -> mt: `table` | `nil`

## Parameters:
1. `name`: The metatable identifier/name.

## Returns:
1. `mt`: The metatable or `nil` if no metatable was registered with this name.

## Example code

A code which adds a `DotProduct` method to `Vec2`.

```lua
local vec2meta = GetMetatable("vec2")
function vec2meta:DotProduct(vec)
	AssertMetatable(vec, "vec2")

	return self.x * vec.x + self.y * vec.y
end
```
