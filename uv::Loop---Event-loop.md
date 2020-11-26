The event loop is the central part of libuv/uvpp’s functionality. It takes care of polling for i/o and scheduling callbacks to be run based on different sources of events.

# Static method

    static Loop *getDefault()

Returns the initialized default loop.

# Constructor

    Loop()

Initializes the given `uv::Loop` structure.

# Methods

    void configure(Option, ...)

Set additional loop options. You should normally call this before the first call to uv_run() unless mentioned otherwise.
>     void configure(uv::Loop::OptionBlockSignal, const int sig)
> Block a signal when polling for new events. The second argument to configure() is the signal number.
***
    void close()

Releases all internal loop resources. Call this function only when the loop has finished executing and all open handles and requests have been closed, or it will raise Error EBUSY. After this function returns, the user can free the memory allocated for the loop.
***
    void run(const RunMode mode = uv::Loop::RunMode::Default)

This function runs the event loop. It will act differently depending on the specified mode:

* `uv::Loop::RunMode::Default`: Runs the event loop until there are no more active and referenced handles or requests. Returns non-zero if uv_stop() was called and there are still active handles or requests. Returns zero in all other cases.
* `uv::Loop::RunMode::Once`: Poll for i/o once. Note that this function blocks if there are no pending callbacks. Returns zero when done (no active handles or requests left), or non-zero if more callbacks are expected (meaning you should run the event loop again sometime in the future).
* `uv::Loop::RunMode::NoWait`: Poll for i/o once but don’t block if there are no pending callbacks. Returns zero if done (no active handles or requests left), or non-zero if more callbacks are expected (meaning you should run the event loop again sometime in the future).

`uv::Loop#run()` is not reentrant. It must not be called from a callback.
***
    bool alive()

Returns true if there are referenced active handles, active requests or closing handles in the loop.
***
    void stop()

Stop the event loop, causing `uv::Loop#run()` to end as soon as possible. This will happen not sooner than the next loop iteration. If this function was called before blocking for i/o, the loop won’t block for i/o on this iteration.
***
    int backend_fd()

Get backend file descriptor.

This can be used in conjunction with `uv::Loop#run(uv::Loop::RunMode::NoWait)` to poll in one thread and run the event loop’s callbacks in another see test/test-embed.c for an example.
***
    int backend_timeout

Get the poll timeout. The return value is in milliseconds, or -1 for no timeout.
***
    uint64_t now()

Return the current timestamp in milliseconds. The timestamp is cached at the start of the event loop tick, see `uv::Loop#update_time()` for details and rationale.

The timestamp increases monotonically from some arbitrary point in time. Don’t make assumptions about the starting point, you will only get disappointed.
***
    void update_time()

Update the event loop’s concept of “now”. Libuv/uvpp caches the current time at the start of the event loop tick in order to reduce the number of time-related system calls.

You won’t normally need to call this function unless you have callbacks that block the event loop for longer periods of time, where “longer” is somewhat subjective but probably on the order of a millisecond or more.
***
    template<class P>
    using WalkCb = void (*)(Handle *handle, P *arg);

    template<class P = void>
    void walk(const WalkCb<P> cb, P *arg = nullptr)

Walk the list of handles: `cb` will be executed with the given `arg`.
***
    void fork()

Reinitialize any kernel state necessary in the child process after a fork(2) system call.

Previously started watchers will continue to be started in the child process.

It is necessary to explicitly call this function on every event loop created in the parent process that you plan to continue to use in the child, including the default loop (even if you don’t continue to use it in the parent). This function must be called before calling `uv::Loop#run()` or any other API function using the loop in the child. Failure to do so will result in undefined behaviour, possibly including duplicate events delivered to both parent and child or aborting the child process.

When possible, it is preferred to create a new loop in the child process instead of reusing a loop created in the parent. New loops created in the child process after the fork should not use this function.

This function is not implemented on Windows, where it raises ENOSYS.

**Caution**

This function is experimental. It may contain bugs, and is subject to change or removal. API and ABI stability is not guaranteed.
***
    template<class V>
    V *get()

    template<class V = void>
    void set(V *data)

Get & Set Loop data type.
You can get/set your own data there.
