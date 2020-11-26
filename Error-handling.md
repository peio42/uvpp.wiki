In uvpp, errors are raised through the object uv::Error.

    try {
      // ...
    } catch (uv::Error &e) {
      // An error occured
    }

# API

    const char *name()

Returns the error name.

    const char *message()

Returns the error message.
