# Lab: Lab: Phase 1 kickoff

Sat Dec 12, 2026
Phase 1 / Kickoff

## Goal
Print a baseline curl-v request sent to httpbin.org. Each line will be labeled in Week 1.

## Commands I ran
```
curl -v https://httpbin.org/get
```

## What I saw (pasted output)
```
* Host httpbin.org:443 was resolved.
* IPv6: (none)
* IPv4: 54.172.45.38, 44.209.237.184, 3.221.253.123
*   Trying 54.172.45.38:443...
* Connected to httpbin.org (54.172.45.38) port 443
* ALPN: curl offers h2,http/1.1
* (304) (OUT), TLS handshake, Client hello (1):
*  CAfile: /etc/ssl/cert.pem
*  CApath: none
* (304) (IN), TLS handshake, Server hello (2):
* (304) (IN), TLS handshake, Unknown (8):
* (304) (IN), TLS handshake, Certificate (11):
* (304) (IN), TLS handshake, CERT verify (15):
* (304) (IN), TLS handshake, Finished (20):
* (304) (OUT), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256 / [blank] / UNDEF
* ALPN: server accepted h2
* Server certificate:
*  subject: CN=httpbin.hbin02.postmanlabs.com
*  start date: Nov  5 19:21:40 2026 GMT
*  expire date: Feb  3 19:21:39 2027 GMT
*  subjectAltName: host "httpbin.org" matched cert's "httpbin.org"
*  issuer: C=US; O=Let's Encrypt; CN=YE2
*  SSL certificate verify ok.
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://httpbin.org/get
* [HTTP/2] [1] [:method: GET]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: httpbin.org]
* [HTTP/2] [1] [:path: /get]
* [HTTP/2] [1] [user-agent: curl/8.7.1]
* [HTTP/2] [1] [accept: */*]
> GET /get HTTP/2
> Host: httpbin.org
> User-Agent: curl/8.7.1
> Accept: */*
>
* Request completely sent off
< HTTP/2 200
< access-control-allow-credentials: true
< access-control-allow-origin: *
< access-control-expose-headers: Retry-After, RateLimit, RateLimit-Policy, WWW-Authenticate
< content-length: 200
< content-type: application/json
< x-content-type-options: nosniff
< date: Sat, 12 Dec 2026 17:12:48 GMT
<
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Host": "httpbin.org",
    "User-Agent": "curl/8.7.1"
  },
  "method": "GET",
  "origin": "x.x.x.x",
  "url": "https://httpbin.org/get"
}
* Connection #0 to host httpbin.org left intact
```
## What it means (my words)

## Interview question and my answer
"A customer emails: 'Your API isn't working.' They attached a screenshot of an error from their app. Why might you ask them to run the request with curl -v and send you the output instead?"

"A screenshot only shows me the symptom, not the cause. It's the customer's app summarizing the error. curl -v shows me the raw request and response: the > lines are what was sent, the < lines are what came back, plus the connection details. That tells me which side the problem is on.

Running the request outside their app also tells me whether our API is failing or their code is building the request wrong.

When I ask for it, I'd politely ask them to replace their API key or token with 'REDACTED', along with any card or account numbers, because curl -v prints headers in plain text."