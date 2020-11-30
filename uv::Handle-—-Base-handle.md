`uv::Handle` is the base type for all uvpp handle types.

Any Handle classes can be cast to `uv::Handle` (through `uv::Handle#as_handle()`). To recover child object, you can use `uv::Handle#cast()` method (that will also check for cast-compatibility). All API methods defined here are inherited and work with any handle type.

uvpp/libuv handles are not movable. Pointers to handle structures passed to functions must remain valid for the duration of the requested operation. Take care when using stack allocated handles.

# Data types
    struct Handle

The base uvpp handle type. The handles actually inherit from `uv::THandle<T, S>`, with T being the underlying libuv structure and S the real final handle type. But if you need to manipulate a generic handle, you should always use `uv::Handle`, which you can then use to cast back to its real type if needed.
***
    using AllocCb = void (*)(S *handle, size_t suggested_size, Buffer *buf);

Type definition for callback passed to `uv::Stream#read_start()` and `uv::Udp#recv_start()`. The user must allocate memory and fill the supplied `uv::Buffer` structure. If nullptr is assigned as the buffer’s base or 0 as its length, a ENOBUFS error will be raised in the recv_cb or the read_cb callback.

Each buffer is used only once and the user is responsible for freeing it in the recv_cb or the read_cb callback.

A suggested size (65536 at the moment in most cases) is provided, but it’s just an indication, not related in any way to the pending data to be read. The user is free to allocate the amount of memory they decide.

As an example, applications with custom allocation schemes such as using freelists, allocation pools or slab based allocators may decide to use a different size which matches the memory chunks they already have.

Example:

    uv::Udp udp_handle(uv::Loop::getDefault());
    // ...
    udp_handle.recv_start<[](uv::Udp* handle, size_t suggested_size, uv::Buffer* buf) {
      buf->allocate(suggested_size);
    }, recv_cb>();
***
    using CloseCb = void (*)(S *handle);

Type definition for callback passed to `Handle#close()`.

# Methods
    Handle *as_handle()

Returns `uv::Handle` object from any handle child.
***
    bool active()

Returns true if the handle is active, false if it’s inactive. What “active” means depends on the type of handle:

A `uv::Async` handle is always active and cannot be deactivated, except by closing it with `uv::Async#close()`.
A `uv::Pipe`, `uv::Tcp`, `uv::Udp`, etc. handle - basically any handle that deals with i/o - is active when it is doing something that involves i/o, like reading, writing, connecting, accepting new connections, etc.
A `uv::Check`, `uv::Idle`, `uv::Timer`, etc. handle is active when it has been started with a call to `uv::Check#start()`, `uv::Idle#start()`, etc.
Rule of thumb: if a handle of type `uv::Foo` has a `start()` method, then it’s active from the moment that function is called. Likewise, `uv::Foo#stop()` deactivates the handle again.
***
    bool closing()

Returns true if the handle is closing or closed, false otherwise.
> Note This function should only be used between the initialization of the handle and the arrival of the close callback.
***
    void close(CloseCb cb = nullptr)

    template <CloseCb cb>
    void close()

Request handle to be closed. _cb_ will be called asynchronously after this call. This MUST be called on each handle before memory is released. Moreover, the memory can only be released in _cb_ or after it has returned.

Handles that wrap file descriptors are closed immediately but _cb_ will still be deferred to the next iteration of the event loop. It gives you a chance to free up any resources associated with the handle.

In-progress requests, like `uv::Stream#connect` or `uv::Stream#write`, are cancelled and have their callbacks called asynchronously with status=UV_ECANCELED.
Warning if you use recommended template-form close, the callback won't be called but a ECANCELED would be raised.
***
    void ref()

Reference the given handle. References are idempotent, that is, if a handle is already referenced calling this function again will have no effect.
***
    void unref()

Un-reference the given handle. References are idempotent, that is, if a handle is not referenced calling this function again will have no effect.
***
    bool has_ref()

Returns true if the handle referenced, false otherwise.
***
    void send_buffer_size(int *value)

Gets or sets the size of the send buffer that the operating system uses for the socket.

If *value == 0, then it will set *value to the current send buffer size. If *value > 0 then it will use *value to set the new send buffer size.

This function works for TCP, pipe and UDP handles on Unix and for TCP and UDP handles on Windows.
***
     void recv_buffer_size(int *value)

Gets or sets the size of the receive buffer that the operating system uses for the socket.

If *value == 0, then it will set *value to the current receive buffer size. If *value > 0 then it will use *value to set the new receive buffer size.

This function works for TCP, pipe and UDP handles on Unix and for TCP and UDP handles on Windows.
***
    Loop *getLoop()

Returns handle's loop.
***
    template<class V>
    void set(V *data)

    template<class V>
    V *get()

Gets or sets private data, for your own use.