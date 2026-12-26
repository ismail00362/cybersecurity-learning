# Client-Side vs Server-Side Sessions

## What is a session?

A session is a mechanism that lets an application associate multiple HTTP requests with an authenticated user or other state. Since HTTP is stateless by itself, applications use cookies or other credentials to associate later requests with a session.

## Client-side sessions

In a client-side session design, session data is stored in a cookie held by the client. With Flask's default session implementation, the cookie contents are signed so the server can detect tampering.

Conceptual flow:

1. The user authenticates.
2. The application creates session data and sends a signed cookie.
3. The client sends that cookie with later requests.
4. The server verifies the signature and reads the session data.

A signature provides integrity; it does not encrypt the contents or create a server-side session record. The application must not place sensitive secrets in a signed cookie.

### Logout limitation

Clearing the session and expiring the cookie tells the legitimate browser to discard it. A copy captured before logout may remain cryptographically valid. Without a server-side revocation mechanism, the application cannot necessarily invalidate that copied cookie immediately.

## Server-side sessions

In a server-side session design, the browser stores an opaque, unpredictable session identifier. The server stores the associated session state in a database, cache, or other session store.

Conceptual flow:

1. The user authenticates.
2. The server generates a high-entropy session identifier.
3. The server stores the session record and sends the identifier in a cookie.
4. On later requests, the server looks up the identifier and checks the session state.
5. On logout, the server deletes or revokes the session record and expires the browser cookie.

If the old identifier is replayed after its server-side record has been deleted, the lookup should fail and the protected request should be rejected.

## Comparison

| Property | Client-side signed cookie | Server-side session |
| --- | --- | --- |
| Session state | Stored in the cookie | Stored by the server |
| Client stores | Signed session data | Opaque session identifier |
| Server lookup | Verifies signature and reads cookie | Looks up session identifier |
| Immediate per-session revocation | Requires an additional revocation mechanism | Can be achieved by deleting/revoking the stored record |
| Operational considerations | Cookie size and signing-key protection | Session-store availability, expiry, cleanup, and scaling |

## Cookie attributes are separate controls

- **HttpOnly:** Prevents ordinary client-side JavaScript from reading the cookie. It does not stop the browser from sending it to the server.
- **Secure:** Restricts the cookie to secure transport, normally HTTPS.
- **SameSite:** Controls cookie sending in cross-site contexts and can help reduce some CSRF risks.

These attributes do not replace session expiration, server-side revocation, authorization checks, or protection against session theft.

## Terms

- **Session ID:** An identifier associated with a session, commonly stored in a cookie.
- **Session invalidation:** Making a session no longer acceptable to the server.
- **Session replay:** Reusing a previously captured session cookie or identifier.
- **Session hijacking:** Taking over a valid session by obtaining and using its credential.
- **Session fixation:** Causing a victim to authenticate using a session identifier known or controlled by an attacker.

## Practical verification

For a server-side session lab, verify these cases:

1. No session identifier: protected endpoint rejects the request.
2. Valid session identifier: protected endpoint accepts the request.
3. Logout: server removes or revokes the session record.
4. Old identifier replayed after logout: protected endpoint rejects the request.

## Scope and limitations

This note describes general session architecture. The earlier local Flask lab used Flask's default signed client-side cookie session; it did not yet implement or test a server-side session store. A future lab will implement a simple server-side design for learning and verify its behavior. An in-memory dictionary is suitable only for a short educational demonstration, not production use.
