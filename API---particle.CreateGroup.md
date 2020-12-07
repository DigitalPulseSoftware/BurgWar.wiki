# [API:](API) particle.CreateGroup <img src="images/shared_16.svg" width="32" /> 

## Description:
Creates a new particle group.

Allowed particle types:
- "billboard2d": Regular particles that always face the camera.

## Prototype:
`particle.CreateGroup`(maxParticleCount: `integer`, particleType: `string`) -> group: `ParticleGroup`

## Parameters:
1. `maxParticleCount`: A maximum count of particles that will be handled by this group.
2. `particleType`: A function that will be called when a packet of this kind is retrieved (`nil` can be used to disable this handler).

## Returns:
1. `group`: The newly created `ParticleGroup`.
