# [API:](API) timer.Sleep <img src="images/shared_16.svg" width="32" />

## Description:
Pauses the calling coroutine for a specific duration.

## Prototype:
`timer.Sleep`(time: `integer`)

## Parameters:
1. `time`: Time in milliseconds before resuming.

## Remarks:
1. The time resolution depends on the match tickrate, as the callback will only get called in the tick following the timer expiration.
2. This function can only be called from within a coroutine.
