# AFB Timer functions reference

## TimerHandleT

Members are:

* `count`: integer representing the number of times the timer should run.
* `delay`: millisecond integer representing the delay to wait before and between
 the callback run.
* `uid`: a string identifying the timer.
* `context`: an opaque pointer that can be used in the callback function.
* `evtSource`: a systemd event source struct. Should be NULL.
* `api`: the AFB API pointer.
* `callback`: pointer to a function for the callback to call at timer expiration.
* `freeCB`: a function pointer called after expiration of the timer. Mainly meant
 to release the context pointer.

## void TimerEvtStart(afb_api_t api, TimerHandleT *timerHandle, timerCallbackT callback, void *context)

Starts a timer which invokes the callback when the delay expires for `count`
times.

* `api`: pointer to AFB API.
* `timerHandle`: pointer to struct representing a timer.
* `callback`: pointer to a function for the callback to call at timer expiration.
* `context`: an opaque pointer that can be used in the callback function.

## void TimerEvtStop(TimerHandleT *timerHandle)

Manually stops the timer's run. If the `count` isn't finished then it will end
the timer and no other run will occur.

* `timerHandle`: pointer to struct representing a timer.

## uint64_t LockWait(afb_api_t api, uint64_t utimeout)

It is a function acting like a non-blocking sleep for an API. It lets the main API
event loop run while you are waiting and will unlock at the first received
event and return the remaining time to wait if an event occurs, or 0 if no event
occurred and timeout got hit. Then you have to manually ensure that once an event
has been received it was the one you were waiting for, and if not launch again
the wait with the remaining time returned.

* `api`: pointer to AFB API.
* `timeout`: timeout in microsecond.

Returns the remaining time to wait in microseconds if an event occurs, or 0 if no
event occurred and timeout got hit.
