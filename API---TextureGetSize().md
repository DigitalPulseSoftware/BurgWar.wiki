# [API:](API) [Texture](API#-Texture):GetSize <img src="images/shared_16.svg" width="32" />

## Description:
Retrieve the size of a texture.

## Prototype:
`texture:GetSize`() -> size: `Vec2`

## Returns:
1. `size`: The size of the texture as a Vec2 (x being width and y being height).

## Example code

A simple script which loads a texture and print its size.

```lua
local texture = assets.GetTexture("texture.png")
if (texture) then
	print("Texture size", texture:GetSize())
else
	print("Texture couldn't be loaded")
end
```
