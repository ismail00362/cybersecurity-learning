# Local HTTP Path Enumeration

**Practice dates:** 2026-11-07 and 2026-11-08  
**Level:** Beginner  
**Status:** Completed

## Objective

Compare the HTTP responses for the root directory, an existing file, and a path that does not exist in a local lab. Inspect the response headers and distinguish response time from the file modification time.

## Authorized scope

- Target: `127.0.0.1`
- Port: `8000/tcp`
- Environment: A local Python HTTP server started for this exercise.

## Commands

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/lab-note.txt
curl -i http://127.0.0.1:8000/lab-note.txt
curl -i http://127.0.0.1:8000/missing-page
curl -sS -o /dev/null -w 'Status: %{http_code}\nType: %{content_type}\nDownloaded: %{size_download} bytes\n' http://127.0.0.1:8000/lab-note.txt
curl -sSI http://127.0.0.1:8000/
```

## Observed results

| Request | Observation |
| --- | --- |
| `/` on 2026-11-07 | Returned `HTTP/1.0 200 OK` and a directory listing containing `lab-note.txt`. |
| `/` with `curl -I` on 2026-11-08 | Returned `HTTP/1.0 200 OK`, `Content-Type: text/html; charset=utf-8`, and `Content-Length: 236`. The response body was not displayed. |
| `/lab-note.txt` with `curl -I` on 2026-11-07 | Returned `HTTP/1.0 200 OK`, `Content-Type: text/plain`, and `Content-Length: 45`. `Last-Modified` was `Sat, 07 Nov 2026 19:08:06 GMT`. |
| `/lab-note.txt` with `curl -I` on 2026-11-08 | Returned `HTTP/1.0 200 OK`, `Content-Type: text/plain`, and `Content-Length: 45`. `Last-Modified` remained `Sat, 07 Nov 2026 19:08:06 GMT`. The response `Date` was `Sun, 08 Nov 2026 10:24:23 GMT`. |
| `/lab-note.txt` with `curl -i` on 2026-11-08 | Returned `HTTP/1.0 200 OK` with the same content type, length, and modification time, followed by the text body. The personal body text is omitted from this public note. The response `Date` was `Sun, 08 Nov 2026 10:24:31 GMT`. |
| GET size check on `/lab-note.txt` on 2026-11-08 | The summary showed `Status: 200`, `Type: text/plain`, and `Downloaded: 45 bytes`. This matched the earlier `Content-Length: 45` header. The response body was discarded to `/dev/null`. |
| Security-header check on `/` on 2026-11-08 | `curl -sSI` showed the same response headers as `curl -I`: `HTTP/1.0 200 OK`, server, date, content type, and content length. The inspected response did not include `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, or `Strict-Transport-Security`. |
| `/missing-page` | Returned `HTTP/1.0 404 File not found` and an error response stating that the file was not found. |

The server identified itself as `SimpleHTTP/0.6 Python/3.13.12` in the captured responses.

## Interpretation

The local server returned an HTTP response for each request. The root path showed a directory listing, the existing file was served successfully, and the nonexistent path received a `404`. In this lab, `404` means the server answered but did not find a resource at that path; it is different from a network connection failure.

`curl -I` sends a HEAD request. The server returns response headers without the response body. `curl -i` sends a GET request and displays the headers together with the response body. In the comparison between `curl -I` and `curl -sSI`, both sent HEAD requests and showed the response headers. The added `-sS` options affect curl's progress and error display; because this local request succeeded quickly, no visible difference appeared in the output.

The timestamps describe different events:

- `Date` is when the server generated the response. It changed between requests.
- `Last-Modified` is the file modification time reported for `lab-note.txt`. It stayed the same across the two checks, so the file's reported modification time did not change between them.

`Content-Length: 45` reports the size of the file response body in bytes even when HEAD is used and the body is not sent. The later GET size check measured 45 downloaded bytes, matching that header. `-o /dev/null` discarded the response body instead of displaying or saving it, while `-w` printed the selected summary fields. `Content-Type: text/plain` identifies the file response as plain text. For the root directory, the server returned HTML with UTF-8 encoding.

The four security headers listed above were not present in this local server's response. This is an observation about this simple lab server, not by itself proof of a vulnerability. `Strict-Transport-Security` is intended to instruct browsers to use HTTPS, while this lab request used plain HTTP.

## What I learned

- The URL path selects the resource requested from the server.
- `200 OK` means this server returned a successful response for the tested path.
- A `404` is still an HTTP response; it does not mean that the server was unreachable.
- `curl -I` sends HEAD and displays headers; `curl -i` displays headers and the GET response body.
- `curl -sSI` and `curl -I` both send HEAD; `-sS` changes progress/error display rather than the HTTP method.
- `Content-Length` can be compared with curl's measured download size for a GET response.
- `Date` describes the response time, while `Last-Modified` describes the file's reported modification time.
- A `Server` header is information the server reports about itself; it is not independent proof of its exact software or version.
- The absence of a security header in this test is an observation that requires context before drawing a security conclusion.

## Review questions

1. What does `200 OK` tell you about the tested request?
2. Why does `404` show that the server was reachable?
3. What is the difference between `curl -I` and `curl -i`?
4. Why did `curl -sSI` and `curl -I` look the same in this successful request?
5. How do `Date` and `Last-Modified` differ?
6. Why did `Downloaded: 45 bytes` match `Content-Length: 45` in this GET request?
7. Does the absence of a security header by itself prove a vulnerability?

## References

- [curl manual](https://curl.se/docs/manpage.html)
- [Python `http.server` documentation](https://docs.python.org/3/library/http.server.html)

## Responsible use

The requests in this note were sent only to a local server on `127.0.0.1`. Use path checks only within an authorized scope.
