# [API:](API) print <img src="images/shared_16.svg" width="32" /> 

## Description:
Prints its parameter to the execution output.

## Prototype:
`print`(...)  

## Parameters:
1. `...`: Variadic parameters to print.

## Remarks:
1. This function is from the Lua standard (see [print](https://www.lua.org/manual/5.4/manual.html#pdf-print) in the official Lua manual).
2. This function takes variadic parameters, which means it can take from `0` to `n` parameters.
3. All parameters are converted to string as if [tostring](API---tostring) was called on them before passing them to this function.
4. When called with more than one argument, each printed argument will be separated by a tabulation (`\t` character)

## Example code

```lua
-- Prints "Hello world" to the output
print("Hello world")

-- Prints "true 1.24 str vec2(10, 20)" to the output
print(true, 1.24, "str", Vec2(10, 20))

-- Prints the table pointer (something like "table: 0x7f3fbd713598")
print({ "Hello", "World", key = "value" })
```
