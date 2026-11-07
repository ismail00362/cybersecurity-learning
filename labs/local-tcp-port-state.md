# Local TCP Port State and HTTP Response Experiment

**Date:** 2026-11-06  
**Level:** Beginner  
**Status:** Completed

## Objective

Compare Nmap's view of a local TCP port while an HTTP server is listening and after it stops, then inspect the HTTP responses returned by that server.

## Authorized scope

- Target: `127.0.0.1` (loopback on my own machine)
- Port: `8000/tcp`
- Service: temporary Python HTTP server started for this exercise

## Setup and commands

I started the server in one terminal:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

While it was running, I scanned only port 8000:

```bash
nmap -sT -sV -p 8000 --reason 127.0.0.1
```

I inspected the HTTP responses with:

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
curl -i -X OPTIONS http://127.0.0.1:8000/
```

Then I stopped the server with `Ctrl+C`, repeated the Nmap scan, and tried a `curl` GET again.

## Observed results

| Check | Observation |
| --- | --- |
| Nmap while the server was running | `8000/tcp` was `open`; service was identified as HTTP; reason shown was `syn-ack`; version fingerprint shown was `SimpleHTTPServer 0.6 (Python 3.13.12)`. |
| `curl -i` GET while running | Received `HTTP/1.0 200 OK`, response headers, and the page body. |
| `curl -I` HEAD while running | Received `HTTP/1.0 200 OK` and headers without the response body. |
| `curl -i -X OPTIONS` while running | Received `HTTP/1.0 501 Unsupported method ('OPTIONS')`; this server did not support that method. |
| Nmap after stopping the server | Port 8000 was reported as `closed`. The full output and exact reason field were not saved. |
| `curl` after stopping the server | The connection failed before an HTTP status was received. The exact error text was not saved. |

## Interpretation

- `open` means the TCP scan received a response consistent with a service accepting connections on that port at scan time. `syn-ack` was the recorded reason for the open result.
- The service/version text is Nmap's fingerprint based on the response it observed. It is useful evidence, but it is not proof of a vulnerability or a guarantee that every displayed version detail is exact.
- After I stopped the local server, Nmap reported the port as `closed`. This is consistent with the host responding that no process was accepting a TCP connection on that port. I did not preserve the exact reason field, so I do not claim a specific packet reason here.
- `curl` works at the HTTP layer only after it can establish a connection. Since the connection failed after shutdown, there was no HTTP status code to interpret.
- An open TCP port does not imply that every HTTP method is supported: this server answered the `OPTIONS` request with `501`.

## Reading the key fields

| Field | Meaning in this exercise |
| --- | --- |
| `8000/tcp` | Port number and transport protocol selected for scanning. |
| `open` / `closed` | Nmap's inferred TCP port state at the time of the scan. |
| `http` | Service identification associated with the port. |
| `SimpleHTTPServer 0.6 (Python 3.13.12)` | Version fingerprint reported by Nmap's service detection. |
| `syn-ack` | Response Nmap reported as the reason for the open state. |
| HTTP status such as `200` or `501` | Result returned by the HTTP server after a connection and HTTP request succeeded. |

## What I learned

- Nmap's port state and `curl`'s HTTP status answer different questions: whether a TCP service appears available versus how an HTTP request was handled.
- `-sV` asks Nmap to probe a detected service for identification details; the result is a fingerprint to verify, not a vulnerability finding.
- `curl -i` includes response headers and body; `curl -I` sends a HEAD request and displays headers without the body.
- A failed connection after stopping the server is not an HTTP `404`: no HTTP response was received at all.
- I should save complete terminal output next time if I want to report the exact closed-port reason.

## Review questions

1. What evidence in the scan supported the `open` state?
2. Why is a failed TCP connection different from an HTTP `404` response?
3. What extra information did `-sV` provide compared with a state-only scan?
4. Does a service/version fingerprint prove that the service is vulnerable? Why not?

## References

- [Nmap Reference Guide: Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)
- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Python `http.server` documentation](https://docs.python.org/3/library/http.server.html)
- [curl manual](https://curl.se/docs/manpage.html)

## Responsible use

This exercise was limited to a server bound to loopback on my own machine. Do not scan systems without explicit authorization.
