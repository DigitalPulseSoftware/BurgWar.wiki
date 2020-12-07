# [API:](API) pprint <img src="images/shared_16.svg" width="32" /> 

## Description:
Prints its parameter to the execution output in a pretty way.

This function does the same as [print](API---print) but is able to pretty-print tables.

## Prototype:
`pprint`(...)  

## Parameters:
1. `...`: Variadic parameters to print.

## Remarks:
2. This function takes variadic parameters, which means it can take from `0` to `n` parameters.
3. All parameters are converted to string as if [tostring](API---tostring) (with the second parameter set to true) was called on them before passing them to this function.
4. When called with more than one argument, each printed argument will be separated by a tabulation (`\t` character)

## Example code

```lua
-- Prints "Hello world" to the output
pprint("Hello world")

-- Prints "true 1.24 str vec2(10, 20)" to the output
pprint(true, 1.24, "str", Vec2(10, 20))

--[[ 
Prints the table content:
{
    1 = Hello
    2 = World
    key = value
}
]]
pprint({ "Hello", "World", key = "value" })
```
