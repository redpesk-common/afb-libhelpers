# Escaping helpers functions reference

## char *escape_url(const char *base, const char *path, const char * const *args, size_t *length)

Escapes an `url` and `arguments` and returns it as a string.

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `args`: optional array of arguments provided for the GET request.
* `length`: length of the returned `url`.

Returns the escaped `url`.

## const char *escape_args(const char * const *args, size_t *length)

Escapes an array of arguments and returns the length of the escaped arguments
string.

* `args`: array of arguments provided for the GET request.
* `length`: length of the returned `arguments`.

Returns the escaped `arguments`.

## const char *escape_str(const char *str, size_t *length)

Escapes a string and returns it.

* `str`: the string to escape.
* `length`: length of the returned string.

Returns the escaped string.

## const char **unescape_args(const char *args)

Unescapes an argument and returns it.

* `args`: the argument to unescape.
