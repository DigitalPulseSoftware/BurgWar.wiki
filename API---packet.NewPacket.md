# [API:](API) packet.NewPacket <img src="images/shared_16.svg" width="32" /> 

## Description:
Instantiate a new packet, associated with a particular name (that will serve upon reception).

## Prototype:
`packet.NewPacket`(name: `string`) -> packet: `OutgoingNetworkPacket`

## Parameters:
1. `name`: The packet name.

## Returns:
1. `packet`: An empty packet that can now be used to write data in it.
