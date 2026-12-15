# Task 1.1
Request URL : chrome://favicon2/?size=24&scaleFactor=2.0000000298023224x&showFallbackMonogram=&pageUrl=https%3A%2F%2Fwww.youtube.com%2F
Request method : GET
Status code : 200 OK
Referrer policy : strict-origin-when-cross-origin
cache-control: no-cache
content-security-policy : child-src 'none';object-src 'none';require-trusted-types-for 'script';script-src chrome://resources 'self';trusted-types;frame-ancestors 'none';
x-frame-options : DENY

# Task 1.2
Microsoft Windows [Version 10.0.26300.10075]
(c) Microsoft Corporation. All rights reserved.

C:\Users\makam>curl -v http://example.com
* Host example.com:80 was resolved.
* IPv6: (none)
* IPv4: 104.20.23.154, 172.66.147.243
*   Trying 104.20.23.154:80...
* Established connection to example.com (104.20.23.154 port 80) from 10.53.116.32 port 62078
* using HTTP/1.x
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.23.0
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< Date: Tue, 15 Dec 2026 06:24:52 GMT
< Content-Type: text/html; charset=utf-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< Server: cloudflare
< Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
< Allow: GET, HEAD
< Accept-Ranges: bytes
< Age: 6685
< cf-cache-status: HIT
< CF-RAY: a6a35e26f95523ff-BOM
< alt-svc: h3=":443"; ma=86400
<
<!doctype html><html lang=en><head><meta charset=utf-8><link rel=icon href=data:,><meta name=viewport content="width=device-width,initial-scale=1"><title>Example Domain</title><style>html{color-scheme:light dark;background:light-dark(#eee,#222)}body{font:16px/1.6 system-ui,sans-serif;max-width:26em;margin:auto;padding:25vh 2em 2em;text-align:center}</style></head><body><p>This domain is for use in documentation examples without needing permission. This is not a service; avoid relying on it for testing and monitoring purposes.</p><script src=/s.js></script></body></html>
* Connection #0 to host example.com:80 left intact

C:\Users\makam>curl -I http://example.com
HTTP/1.1 200 OK
Date: Tue, 15 Dec 2026 06:25:20 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 12110
cf-cache-status: HIT
CF-RAY: a6a35ed9bb0d3ad7-BOM
alt-svc: h3=":443"; ma=86400


C:\Users\makam>curl -v -X POST -d "name=Ali" http://httpbin.org/post
Note: Unnecessary use of -X or --request, POST is already inferred.
* Host httpbin.org:80 was resolved.
* IPv6: (none)
* IPv4: 3.221.253.123, 54.172.45.38, 44.209.237.184
*   Trying 3.221.253.123:80...
*   Trying 54.172.45.38:80...
* Established connection to httpbin.org (3.221.253.123 port 80) from 10.53.116.32 port 49811
* using HTTP/1.x
> POST /post HTTP/1.1
> Host: httpbin.org
> User-Agent: curl/8.23.0
> Accept: */*
> Content-Length: 8
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 8 bytes
< HTTP/1.1 200 OK
< access-control-allow-credentials: true
< access-control-allow-origin: *
< access-control-expose-headers: Retry-After, RateLimit, RateLimit-Policy, WWW-Authenticate
< content-length: 367
< content-type: application/json
< x-content-type-options: nosniff
< date: Tue, 15 Dec 2026 06:25:40 GMT
<
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Content-Length": "8",
    "Content-Type": "application/x-www-form-urlencoded",
    "Host": "httpbin.org",
    "User-Agent": "curl/8.23.0"
  },
  "method": "POST",
  "origin": "106.192.46.139",
  "url": "http://httpbin.org/post",
  "data": "",
  "files": {},
  "form": {
    "name": "Ali"
  },
  "json": null
}
* Connection #0 to host httpbin.org:80 left intact

C:\Users\makam>

