# Ismail | Cybersecurity Learning Portfolio

A structured record of my cybersecurity studies and authorized hands-on practice. I use this repository to explain concepts, document my reasoning, and track progress over time.

## Scope and principles

- Practice only in environments where I have explicit authorization, such as TryHackMe rooms and CTF labs.
- Focus on understanding the underlying concepts and interpreting evidence, not just collecting commands or answers.
- Keep notes reproducible, concise, and honest about uncertainty and limitations.
- Never publish credentials, tokens, private data, or room flags and target-specific solutions.

## Learning path

Topics will be added as I study and practice them:

1. Networking and Linux foundations
2. Reconnaissance and enumeration
3. Web application security
4. Linux and Windows security fundamentals
5. Reporting, remediation, and professional methodology

## Recent progress

- **2026-12-26 — Session architecture concepts:** documented the distinction between signed client-side sessions and server-side sessions, including why deleting a cookie in the browser does not revoke a copied Flask session cookie. See [Client-Side vs Server-Side Sessions](notes/client-side-vs-server-side-sessions.md).
- **2026-12-26 — Burp Suite workflow:** documented the Proxy, HTTP history, and Repeater workflow used to inspect requests and manually replay a cookie in the local lab. See [Burp Proxy and Repeater Basics](labs/burp-proxy-and-repeater-basics.md).
- **2026-12-20 — Local session cookie and logout analysis:** used Burp Suite Repeater against a local Flask application to inspect cookie issuance, authenticated access, logout behavior, and replay of the old cookie. The replay succeeded; the interpretation is clarified in [Local Session Cookie and Logout Analysis](labs/local-session-cookie-and-logout-analysis.md).
- **2026-12-20 — Local HTTP request and response analysis:** inspected a complete local HTTP exchange with `curl -v`, reviewed request/response headers, and compared the local server's responses to HTTP methods in [Local HTTP Request and Response Analysis](labs/local-http-request-response-analysis.md).
- **2026-11-07 — Local HTTP path checks:** compared a directory listing, an existing file, and a missing path; documented the observed `200` and `404` responses in [Local HTTP Path Enumeration](labs/local-http-path-enumeration.md).
- **2026-11-06 — Local TCP and HTTP behavior:** compared port `8000/tcp` while a local server was running and after it stopped; documented Nmap's open/closed observations and the HTTP method responses in [Local TCP Port State and HTTP Response Experiment](labs/local-tcp-port-state.md).
- **Completed — Further Nmap concepts:** recorded a sanitized concept summary in [Further Nmap](labs/tryhackme-further-nmap.md), without room flags or target-specific answers.

## Next learning focus

Build and test a small server-side session implementation in the local lab. Verify that logout removes the server-side session record and that replaying the old session ID is rejected. Keep the test local and document only observed results.

## Repository map

| Path | Purpose |
| --- | --- |
| [`notes/nmap-scan-concepts.md`](notes/nmap-scan-concepts.md) | General notes on TCP and UDP scanning, scan states, and interpreting results |
| [`labs/tryhackme-further-nmap.md`](labs/tryhackme-further-nmap.md) | Sanitized concept summary for the completed Further Nmap room |
| [`labs/local-tcp-port-state.md`](labs/local-tcp-port-state.md) | Localhost exercise comparing TCP port state and HTTP behavior |
| [`labs/local-http-path-enumeration.md`](labs/local-http-path-enumeration.md) | Local HTTP exercise comparing a directory listing, an existing file, and a missing path |
| [`labs/local-http-request-response-analysis.md`](labs/local-http-request-response-analysis.md) | Local HTTP request/response structure, methods, headers, and cookie/token theory |
| [`labs/burp-proxy-and-repeater-basics.md`](labs/burp-proxy-and-repeater-basics.md) | Burp Suite Proxy, HTTP history, and Repeater workflow in the local lab |
| [`labs/local-session-cookie-and-logout-analysis.md`](labs/local-session-cookie-and-logout-analysis.md) | Local Flask session-cookie issuance, authenticated requests, logout, and old-cookie replay |
| [`notes/client-side-vs-server-side-sessions.md`](notes/client-side-vs-server-side-sessions.md) | Session storage models, logout semantics, and invalidation concepts |
| `notes/` | Concept notes organized by topic as the portfolio grows |
| `labs/` | Sanitized reports from authorized training labs |

## Documentation standard

Each study entry should capture:

- Learning objective and short concept explanation
- Authorized platform or lab context
- Date, commands used, and the purpose of important options
- Observations and what the evidence does or does not show
- Lessons learned, limitations, references, and review questions

## Current focus

I am building on basic networking knowledge and experience with Kali Linux, TryHackMe, and CTF exercises. My current focus is web application security, especially HTTP, cookies, authentication, and session management.

## Responsible use

All practical work described here is for authorized training environments. The techniques and commands must not be used against systems without permission.
