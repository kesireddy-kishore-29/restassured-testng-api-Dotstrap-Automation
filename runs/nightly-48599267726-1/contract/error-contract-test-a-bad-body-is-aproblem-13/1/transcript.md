# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 64 | `qa-9e2fa1bc-8ab6-4782-8eba-d92156497c20` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-2ac23edd-3cd3-4304-a0b3-351661105895` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-d671384d-7893-41b1-b2fb-d986e8df9c95` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-a2e3cb10-0107-484d-b1ff-59e1adc5c327` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 30 | `qa-e1979307-5303-4dc3-bfee-e7d23fd4df34` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-cc481a7e-0932-4be5-8013-cfbe0bbbe957` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b948052d-29b4-4c52-be01-538aaaefe317` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-59d60e93-b072-4958-8268-87c2a9d482a5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ce900f27-b8f9-4c3d-a4ef-6d21f52ab419` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-bdc15dbd-eb70-4c48-a654-8f7d01d5edd5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e2fa1bc-8ab6-4782-8eba-d92156497c20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2fa1bc-8ab6-4782-8eba-d92156497c20
Content-Type: application/json

--- request body ---
{"handle":"qa-78af3fbfb532","displayName":"QA 78af3fbfb532","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e2fa1bc-8ab6-4782-8eba-d92156497c20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-78af3fbfb532
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c3546cc-f40b-42c0-8007-009cf58ed0f5","handle":"qa-78af3fbfb532","displayName":"QA 78af3fbfb532","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.648295198Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ac23edd-3cd3-4304-a0b3-351661105895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac23edd-3cd3-4304-a0b3-351661105895
Content-Type: application/json

--- request body ---
{"handle":"qa-43081bb25f0a","displayName":"QA 43081bb25f0a","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac23edd-3cd3-4304-a0b3-351661105895
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Location: /v1/accounts/qa-43081bb25f0a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d2005d3-a998-4b24-a61f-4d8b87fb16ef","handle":"qa-43081bb25f0a","displayName":"QA 43081bb25f0a","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.735769739Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d671384d-7893-41b1-b2fb-d986e8df9c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d671384d-7893-41b1-b2fb-d986e8df9c95
Content-Type: application/json

--- request body ---
{"handle":"qa-78af3fbfb532","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d671384d-7893-41b1-b2fb-d986e8df9c95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c3546cc-f40b-42c0-8007-009cf58ed0f5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a2e3cb10-0107-484d-b1ff-59e1adc5c327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e3cb10-0107-484d-b1ff-59e1adc5c327
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-43081bb25f0a","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2e3cb10-0107-484d-b1ff-59e1adc5c327
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_98ee487a-aea5-41b9-aa83-25ee5055637e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_98ee487a-aea5-41b9-aa83-25ee5055637e","subject":"Error contract","status":"open","region":"eu","participants":["qa-78af3fbfb532","qa-43081bb25f0a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.798152866Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_98ee487a-aea5-41b9-aa83-25ee5055637e/messages
correlation: qa-e1979307-5303-4dc3-bfee-e7d23fd4df34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1979307-5303-4dc3-bfee-e7d23fd4df34
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1979307-5303-4dc3-bfee-e7d23fd4df34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_98ee487a-aea5-41b9-aa83-25ee5055637e/messages","correlationId":"qa-e1979307-5303-4dc3-bfee-e7d23fd4df34"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cc481a7e-0932-4be5-8013-cfbe0bbbe957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc481a7e-0932-4be5-8013-cfbe0bbbe957
Content-Type: application/json

--- request body ---
{"handle":"qa-43081bb25f0a","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc481a7e-0932-4be5-8013-cfbe0bbbe957
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d2005d3-a998-4b24-a61f-4d8b87fb16ef"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b948052d-29b4-4c52-be01-538aaaefe317

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b948052d-29b4-4c52-be01-538aaaefe317
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b948052d-29b4-4c52-be01-538aaaefe317
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-59d60e93-b072-4958-8268-87c2a9d482a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59d60e93-b072-4958-8268-87c2a9d482a5
Content-Type: application/json

--- request body ---
{"handle":"qa-43081bb25f0a","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59d60e93-b072-4958-8268-87c2a9d482a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59d60e93-b072-4958-8268-87c2a9d482a5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce900f27-b8f9-4c3d-a4ef-6d21f52ab419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce900f27-b8f9-4c3d-a4ef-6d21f52ab419
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce900f27-b8f9-4c3d-a4ef-6d21f52ab419
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bdc15dbd-eb70-4c48-a654-8f7d01d5edd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdc15dbd-eb70-4c48-a654-8f7d01d5edd5
Content-Type: application/json

--- request body ---
{"handle":"qa-78af3fbfb532","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdc15dbd-eb70-4c48-a654-8f7d01d5edd5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bdc15dbd-eb70-4c48-a654-8f7d01d5edd5"}
```
