# Local Session Cookie and Logout Analysis

**Date:** 2026-12-20  
**Environment:** Authorized local application at `127.0.0.1:5000`  
**Tools:** Burp Suite Community Edition (Proxy / HTTP history / Repeater)

## Objective

Observe how a local application issues a session cookie, uses it to authenticate a request, and behaves after logout. The goal is to distinguish deleting a cookie in the client from invalidating the corresponding session on the server.

## Observed workflow

1. Requested `GET /profile` without a session cookie.
   - **Observed:** `401 Unauthorized` with an authentication error.
   - **Interpretation:** The request without a valid session was not authenticated.

2. Submitted a login request to `POST /login`.
   - **Observed:** `200 OK`, a JSON login-success message, and a `Set-Cookie` response header issuing a session cookie.
   - **Observed cookie attributes:** `HttpOnly`, `Path=/`, and `SameSite=Lax`.
   - **Note:** The cookie value is intentionally omitted. It is a credential and must not be published.

3. Requested `GET /profile` with the issued session cookie.
   - **Observed:** `200 OK` and a JSON response identifying the lab user.
   - **Interpretation:** The session cookie was accepted for authentication.

4. Sent a logout request to `GET /logout` with the session cookie.
   - **Observed:** `200 OK`, a logout-success message, and a `Set-Cookie` header that expired the cookie using an empty value, an expiration date in the past, and `Max-Age=0`.
   - **Interpretation:** The response instructed the client to remove the cookie.

5. Replayed the old session cookie in a new `GET /profile` request after logout.
   - **Observed:** `200 OK` and the lab user's profile response.
   - **Interpretation:** The server still accepted the old session after logout.

6. Repeated `GET /profile` without a cookie.
   - **Observed:** `401 Unauthorized`.
   - **Interpretation:** The endpoint requires an authenticated session; the old cookie's continued acceptance is not explained by anonymous access.

## Finding

The local application demonstrates **improper session invalidation**: logout expires the cookie in the client, but the server continues to accept the previously issued session identifier.

This is an observed behavior in this local lab, not evidence about any third-party application. If the old session identifier were exposed, it could remain usable after the user logs out until the server-side session expires or is otherwise invalidated.

## Security lesson

Client-side cookie deletion and server-side session invalidation are different operations:

- Expiring a cookie tells the browser to stop storing/sending it.
- Server-side invalidation makes the session identifier unusable even if a client still possesses a copy.

A robust logout flow should invalidate the session on the server and expire the cookie on the client. A useful verification is to replay the old session identifier after logout and confirm that the protected endpoint rejects it.

## Limitations

- Tests were performed only against the local training application at `127.0.0.1:5000`.
- The result is based on the observed HTTP responses; application source code was not reviewed here.
- The session cookie value is deliberately redacted and must never be committed to the repository.
- Cookie flags such as `HttpOnly` and `SameSite` provide protections for specific risks; they do not replace server-side session invalidation.
