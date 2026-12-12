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
Initial information about my connection settings

## Interview question and my answer