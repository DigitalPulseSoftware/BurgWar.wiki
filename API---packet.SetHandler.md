# [API:](API) packet.SetHandler <img src="images/shared_16.svg" width="32" /> 

## Description:
Associate a callback function with a packet name.

## Prototype:
`packet.SetHandler`(name: `string`, handler: `function` | `nil`)

## Parameters:
1. `name`: The packet name.
2. `handler`: A function that will be called when a packet of this kind is retrieved (`nil` can be used to disable this handler).
