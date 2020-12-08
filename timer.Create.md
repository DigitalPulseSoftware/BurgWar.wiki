# [API:](API) timer.Create <img src="images/shared_16.svg" width="32" />

## Description:
Sets a timer which executes a function once the timer expires.

## Prototype:
`timer.Create`(time: `integer`, callback: `function`)

## Parameters:
1. `time`: Time in milliseconds before triggering callback.
1. `callback`: Callback to be called

## Remarks:
1. The callback function will be triggered in the main Lua thread and not in a coroutine.
2. The time resolution depends on the match tickrate, as the callback will only get called in the tick following the timer expiration.
