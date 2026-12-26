# Local Session Cookie and Logout Analysis

**Date:** 2026-12-20  
**Environment:** Authorized local Flask application at `127.0.0.1:5000`  
**Tools:** Burp Suite Community Edition (Proxy / HTTP history / Repeater)

## Objective

Observe how a local application issues a session cookie, uses it to authenticate a request, and behaves after logout. The goal is to distinguish client-side cookie deletion from actual invalidation of a session.

## Observed workflow

1. Requested `GET /profile` without a session cookie.
   - **Observed:** `401 Unauthorized`.
   - **Interpretation:** The request was not authenticated.

2. Submitted a login request to `POST /login`.
   - **Observed:** `200 OK`, a JSON login-success message, and a `Set-Cookie` response header.
   - **Observed cookie attributes:** `HttpOnly`, `Path=/`, and `SameSite=Lax`.
   - **Security note:** The cookie value is intentionally omitted because it is an authentication credential.

3. Requested `GET /profile` with the issued cookie.
   - **Observed:** `200 OK` and a JSON response identifying the lab user.
   - **Interpretation:** The application accepted the cookie for authentication.

4. Sent the logout request with the cookie.
   - **Observed:** `200 OK`, a logout-success response, and a `Set-Cookie` header instructing the client to expire the cookie.
   - **Method note:** Earlier notes recorded the logout request as `GET /logout`, while the reviewed lab source in the learning context defines the route as `POST /logout`. Confirm the actual request method against the running lab before treating the method as definitive.

5. Replayed the old cookie in a new `GET /profile` request after logout.
   - **Observed:** `200 OK` and the lab user's profile response.
   - **Interpretation:** The old cookie was still accepted by the application.

6. Requested `GET /profile` without a cookie after logout.
   - **Observed:** `401 Unauthorized`.
   - **Interpretation:** The protected endpoint requires a session cookie; the replay result was not caused by anonymous access.

## Correct interpretation: Flask's default session model

The lab used Flask's default session mechanism. Flask's default session is a **signed client-side cookie session**: session data is serialized into a cookie and protected with a signature. The server verifies the signature when the cookie is sent back; it does not automatically maintain a server-side session record that can be deleted on logout.

Calling `session.clear()` clears the session data for the response and causes the browser to receive an expired/replacement cookie. However, it does not revoke a previously copied cookie. If an old cookie is still correctly signed and otherwise valid, Flask can accept it when it is replayed.

Therefore, the observed replay is an expected limitation of relying on Flask's default signed-cookie session for immediate per-session revocation. It should **not** be described as proof that a server-side session store failed to invalidate a session; this lab did not use a server-side session store.

## Security lessons

- Deleting a cookie from the browser and revoking a copied session credential are different operations.
- `HttpOnly` restricts access from client-side JavaScript; it does not revoke a cookie.
- `SameSite` controls when cookies are sent in cross-site contexts; it does not revoke a cookie.
- A signed cookie protects integrity, but signing alone does not provide a server-side revocation list.
- If immediate per-session revocation is required, use a server-side session design or another explicit revocation mechanism, then verify that the old identifier is rejected after logout.

## Limitations

- All tests were performed against the local training application only.
- The report records observed HTTP behavior; it does not claim that every Flask application behaves identically.
- The cookie value and secret key are deliberately omitted. Never commit session cookies, secret keys, OAuth secrets, or other credentials.
- The server-side session design has not yet been implemented or tested in this lab.

## Next step

Build a small educational server-side session implementation in the local lab. Test login, authenticated profile access, logout, and replay of the old session ID. Record the actual results only after the tests are run.
