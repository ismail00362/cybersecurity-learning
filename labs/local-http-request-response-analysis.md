# Local HTTP Request and Response Analysis

**Date:** 2026-12-20  
**Environment:** Authorized local lab on `127.0.0.1:8000`, using Python's built-in `http.server` and `curl`.

## Objective

Understand the structure of an HTTP request and response, inspect basic request and response headers, and distinguish server responses to supported and unsupported methods.

## Commands and observations

### 1. Inspect a complete HTTP exchange

Command:

```bash
curl -v http://127.0.0.1:8000/
```

Observed in the lab:

- The client connected to `127.0.0.1:8000`.
- The request used `GET / HTTP/1.1`.
- Request headers included `Host: 127.0.0.1:8000`, `User-Agent: curl/8.21.0`, and `Accept: */*`.
- The server returned `HTTP/1.0 200 OK`.
- Response headers included `Server: SimpleHTTP/0.6 Python/3.14.7`, `Content-type: text/html`, `Content-Length: 458`, and `Last-Modified`.

With `curl -v`, lines prefixed by `>` show outgoing request information, lines prefixed by `<` show response information, and lines prefixed by `*` show connection/progress details.

### 2. Test HTTP methods

Commands used:

```bash
curl -i -X OPPTIONS http://127.0.0.1:8000
curl -i -X OPTIONS http://127.0.0.1:8000/
curl -i -X POST http://127.0.0.1:8000
```

Observed:

- The misspelled method `OPPTIONS` returned `501 Unsupported method ('OPPTIONS')`.
- The correctly spelled `OPTIONS` request returned `501 Unsupported method ('OPTIONS')`.
- The `POST` request returned `501 Unsupported method ('POST')`.

These observations describe this Python simple HTTP server, not every HTTP server or web application.

## Concepts learned

- **GET** requests a resource.
- **HEAD** requests response headers without the response body.
- **POST** submits data for processing; the exact behavior depends on the application.
- **OPTIONS** asks about communication options supported for a resource. This lab server returned 501, so it did not provide an `Allow` response for this test.
- **200 OK** indicates a successful request.
- **404 Not Found** indicates the requested resource was not found.
- **405 Method Not Allowed** means the method is not allowed for the target resource.
- **501 Not Implemented** means the server does not support the functionality required to fulfill the request.
- A method being listed or supported does not by itself prove that it is secure or vulnerable.

## Request header notes

- `User-Agent` identifies the client software making the request. It can be changed by the client, but changing it does not automatically change the server's response; application behavior determines whether it matters.
- `Accept` describes the media types the client is willing to receive. `*/*` means any media type is acceptable.
- Request headers are client-supplied input. A server may use them, ignore them, or validate them.

## Session and cookie concepts studied (theory only)

The following concepts were discussed but were **not yet tested in this lab**:

- `Set-Cookie` is a response header used by a server to set a cookie; the browser may later send it in a `Cookie` request header.
- `HttpOnly` prevents client-side JavaScript from reading the cookie through APIs such as `document.cookie`; it does not prevent the browser from sending the cookie to the server.
- `Secure` restricts the cookie to secure transport (HTTPS).
- `SameSite=Strict` restricts sending the cookie in cross-site request contexts and can help mitigate CSRF.
- `Authorization: Bearer <token>` is one common way to send a bearer token. A stolen valid token may allow access as its holder, depending on the token's scope, validity, and server-side controls.
- Session hijacking refers to taking over or impersonating a valid session.

No real credentials, cookies, or tokens were used or recorded.

## Limitations and interpretation

- The observed `501` responses are specific to the Python simple HTTP server used in this exercise. They do not prove that all servers reject these methods.
- A `501` response is not evidence that a method is forbidden for one particular resource; that is the meaning associated with `405`.
- The presence or absence of a header alone does not establish a vulnerability.
- The custom `User-Agent` change was discussed as a concept; it has not been recorded as a verified test result here.

## Next steps

1. Verify a custom `User-Agent` request and compare the server response.
2. Set up a local application that creates a test session cookie.
3. Inspect cookie attributes and request behavior in a controlled lab.
4. Configure Burp Suite and intercept only local lab traffic.
