# HTTP status codes

[Back to the field guide](README.md) · [IANA registry](https://www.iana.org/assignments/http-status-codes/) · [HTTP semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110.html)

**Read the first digit first:** 1xx is interim information, 2xx is success, 3xx is redirection or cache validation, 4xx is a request-side problem, and 5xx is a server-side problem.

| Code | Meaning | Example or next step |
| --- | --- | --- |
| 100 Continue | Server invites the client to send the request body | Interim reply to `Expect: 100-continue`. |
| 101 Switching Protocols | Server agrees to a protocol upgrade | An HTTP/1.1 WebSocket handshake. |
| 200 OK | Request succeeded | Return an event or updated representation. |
| 201 Created | One or more resources were created | Return the new signup; use `Location` to identify it. |
| 202 Accepted | Accepted, but not completed or guaranteed | Queue an export and return a job status URL. |
| 204 No Content | Success with no response body | Delete a signup and don’t parse the response as JSON. |
| 206 Partial Content | Server returns a requested byte range | Resume a download. |
| 301 Moved Permanently | Resource has a permanent new URL | For historical reasons, clients may turn POST into GET. |
| 302 Found | Temporary location | Clients may turn POST into GET. |
| 303 See Other | Fetch the result from a different URL | After a form POST, navigate with GET to a receipt. |
| 304 Not Modified | A cached representation is still valid | Reuse cached body after conditional GET; no new body. |
| 307 Temporary Redirect | Temporary move that preserves method and body | A POST remains a POST. |
| 308 Permanent Redirect | Permanent move that preserves method and body | A moved API endpoint still receives POST. |
| 400 Bad Request | Request cannot be processed due to a client error | Malformed JSON. |
| 401 Unauthorized | Missing or invalid authentication credentials | Sign in or renew token; a server generating 401 must send a `WWW-Authenticate` challenge. |
| 403 Forbidden | Server understood the request but refuses it | A signed-in attendee tries to edit a coordinator’s event. |
| 404 Not Found | Resource not found or server won’t disclose it | Event ID is unknown or deliberately hidden. |
| 405 Method Not Allowed | Method is not supported for this resource | POST to a GET-only endpoint; response includes `Allow`. |
| 409 Conflict | Request conflicts with current resource state | Event is full or a signup already exists. |
| 410 Gone | Resource is unavailable and likely permanently so | Retired endpoint with no replacement. |
| 412 Precondition Failed | A request precondition was false | `If-Match` revision no longer matches. |
| 413 Content Too Large | Body exceeds an accepted size | Reduce attachment size. |
| 415 Unsupported Media Type | Server does not accept that content format | API expects JSON, not XML. |
| 422 Unprocessable Content | Content type and syntax are understood, but its instructions can’t be processed | Valid JSON includes an end date before the start date. |
| 429 Too Many Requests | Client exceeded a rate limit | Honor `Retry-After` if present; back off. |
| 500 Internal Server Error | Unexpected server failure | Look up the request ID in application logs. |
| 502 Bad Gateway | Proxy received an invalid upstream response | Inspect the response and upstream health. |
| 503 Service Unavailable | Server temporarily cannot handle the request | Maintenance or overload; `Retry-After` may be present. |
| 504 Gateway Timeout | Proxy did not get a timely upstream response | Inspect upstream latency and timeout budgets. |

## Worked example: POST /events/42/signups

Return **201** for a new signup; **409** if the last seat was already taken; **401** without credentials; **403** if the account is blocked from signing up. An identical replay with a supported idempotency key should return the original outcome, not reserve a second seat.

### Debugging checklist

1. Inspect the request method, URL, status, response body, and useful headers (`Allow`, `Location`, `Retry-After`, request ID). A network failure may produce **no** HTTP status at all.
2. Give the caller a stable error code, a useful message, and a request ID. Keep stack traces and secrets server-side.
3. Retry only when safe: use bounded exponential backoff with jitter on transient failures, and respect `Retry-After`. Don’t blindly retry a write that could already have succeeded.
