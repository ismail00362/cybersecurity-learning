# Local HTTP Path Enumeration

## Objective

Compare the HTTP responses for the root directory, an existing file, and a path that does not exist in a local lab.

## Authorized Scope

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

## Observed Results

| Request | Observation |
| --- | --- |
| `/` | Returned `HTTP/1.0 200 OK` and a directory listing containing `lab-note.txt`. |
| `/lab-note.txt` with `curl -I` | Returned `HTTP/1.0 200 OK` and response headers without the file body. |
| `/lab-note.txt` with `curl -i` | Returned `HTTP/1.0 200 OK`, headers, and the text-file body. |
| `/missing-page` | Returned `HTTP/1.0 404 File not found` and an error response stating that the file was not found. |

## Interpretation

The local server was reachable and returned an HTTP response for every request. The root path showed a directory listing, the existing file was served successfully, and the nonexistent path received a `404` response. In this lab, `404` means the server answered the request but did not find a resource at that path; it is different from a network connection failure.

The `-I` option made a HEAD request, so curl displayed response headers without the file body. The `-i` option displayed the HTTP response headers together with the body.

## What I Learned

- The URL path selects the resource requested from the server.
- A `200 OK` response indicates that the server returned the requested resource in these tests.
- A `404` response is still an HTTP response; it does not mean the server was unreachable.
- `curl -I` shows headers only, while `curl -i` includes headers and the response body.
