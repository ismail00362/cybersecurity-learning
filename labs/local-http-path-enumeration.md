# Local HTTP Path Enumeration

**Date:** 2026-11-07  
**Level:** Beginner  
**Status:** Completed

## Objective

Compare the HTTP responses for the root directory, an existing file, and a path that does not exist in a local lab.

## Authorized scope

- Target: `127.0.0.1`
- Port: `8000/tcp`
- Environment: A local Python HTTP server started for this exercise.

## Commands

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/lab-note.txt
curl -i http://127.0.0.1:8000/lab-note.txt
curl -i http://127.0.0.1:8000/missing-page
```

## Observed results

| Request | Observation |
| --- | --- |
| `/` | Returned `HTTP/1.0 200 OK` and a directory listing containing `lab-note.txt`. |
| `/lab-note.txt` with `curl -I` | Returned `HTTP/1.0 200 OK` and response headers without the file body. |
| `/lab-note.txt` with `curl -i` | Returned `HTTP/1.0 200 OK`, headers, and a text-file body. The personal body text is omitted from this public note. |
| `/missing-page` | Returned `HTTP/1.0 404 File not found` and an error response stating that the file was not found. |

## Interpretation

The local server was reachable and returned an HTTP response for each request. The root path showed a directory listing, the existing file was served successfully, and the nonexistent path received a `404` response. In this lab, `404` means the server answered but did not find a resource at that path; it is different from a network connection failure.

The `-I` option made a HEAD request, so curl displayed response headers without the file body. The `-i` option displayed the HTTP response headers together with the body.

## What I learned

- The URL path selects the resource requested from the server.
- `200 OK` means this server returned a successful response for the tested path.
- A `404` is still an HTTP response; it does not mean that the server was unreachable.
- `curl -I` shows headers only, while `curl -i` includes headers and the response body.

## Review questions

1. What does `200 OK` tell you about the tested request?
2. Why does `404` show that the server was reachable?
3. What is the difference between `curl -I` and `curl -i`?
4. What kinds of information can HTTP response headers reveal in a general assessment?

## References

- [curl manual](https://curl.se/docs/manpage.html)
- [Python `http.server` documentation](https://docs.python.org/3/library/http.server.html)

## Responsible use

The requests in this note were sent only to a local server on `127.0.0.1`. Use path checks only within an authorized scope.
