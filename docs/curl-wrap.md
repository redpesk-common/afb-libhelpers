# CURL wrapping functions reference

## int curl_wrap_perform (CURL * curl, char **result, size_t * size)

Performs the CURL operation for 'curl' and puts the result in memory. If 'result'
isn't NULL it receives the returned content that must then be freed. If 'size'
isn't NULL, it receives the size of the returned content. Note that if not NULL,
the real content is one byte greater than the read size and the last byte is
zero. This facility allows handling the returned content as a null terminated
C-string.

## void curl_wrap_do(CURL *curl, void (*callback)(void *closure, int status, CURL *curl, const char *result, size_t size), void *closure)

Performs the CURL operation and on success invokes the callback with the
result and size of the operation, or error on a failure.

## int curl_wrap_content_type_is (CURL * curl, const char *value)

Request `Content-Type` information from the curl session with this function.

Returns non-zero value if the CURL content type match the `value` and 0 otherwise.

## long curl_wrap_response_code_get(CURL *curl)

Requests the response code to a CURL operation.

Returns the response code received on success, or 0 on failure.

## CURL *curl_wrap_prepare_get_url(const char *url)

Prepares a CURL GET operation on the URL given as parameter and returns the CURL
pointer.

## CURL *curl_wrap_prepare_get(const char *base, const char *path, const char * const *args)

Prepares a CURL GET operation on the decomposed URL and escapes it. The `url` has been
decomposed in 3 parts:

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `args`: optional array of arguments provided for the GET request.

Returns the prepared CURL request.

## int curl_wrap_add_header(CURL *curl, const char *header)

Adds a header to a CURL operation.

Returns the prepared CURL request.

## int curl_wrap_add_header_value(CURL *curl, const char *name, const char *value)

Adds a tuple `name`, `value` to the header of a CURL operation.

Returns the prepared CURL request.

## CURL *curl_wrap_prepare_post_url_data(const char *url, const char *datatype, const char *data, size_t szdata)

Prepares a CURL POST operation on the provided `url`.

* `url`: an HTTP URL.
* `datatype`: HTTP `Content-Type` to use for the operation.
* `data`: data to send.
* `szdata`: size of the data to send.

Returns the prepared CURL request.

## CURL *curl_wrap_prepare_post_simple_unescaped(const char *base, const char *path, const char *args)

Prepares a CURL POST operation on an unescaped `url` with arguments provided as
a simple string.

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `args`: optional arguments for the HTTP POST request.

Returns the prepared CURL request.

## CURL *curl_wrap_prepare_post_simple_escaped(const char *base, const char *path, char *args)

Prepares a CURL POST operation on an escaped `url` with arguments provided as
a simple string.

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `args`: optional arguments for the HTTP POST request.

Returns the prepared CURL request.

## CURL *curl_wrap_prepare_post_unescaped(const char *base, const char *path, const char *separator, const char * const *args)

Prepares a CURL POST operation on an unescaped `url` with arguments provided as
an array of string concatenated with a provided separator string.

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `separator`: string used as a separator when concatenating the arguments.
* `args`: optional array of arguments for the HTTP POST request.

Returns the prepared CURL request.

## CURL *curl_wrap_prepare_post_escaped(const char *base, const char *path, const char * const *args)

Prepares a CURL POST operation on an unescaped `url` with arguments provided as
an array of string concatenated without any separator.

* `base`: representing the FQDN of the URL.
* `path`: the path to the requested page.
* `args`: optional array of arguments for the HTTP POST request.

Returns the prepared CURL request.
