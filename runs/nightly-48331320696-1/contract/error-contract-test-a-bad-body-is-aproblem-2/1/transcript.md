# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-10c9bd16-94f1-4297-b2cc-bc434582c74f` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-98e45773-ac19-4006-898d-cd3d0292e986` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-326e7efe-2d89-4be3-a4ff-14fc53feda3c` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-74df4aa7-d02c-4a24-b1e2-f2f857b78536` |
| 5 | `POST /v1/auth/token` | 422 | 52 | `qa-8a790355-c471-48b0-85da-c4c454a0fea2` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-67b6df49-618b-4b6b-a549-9ed21e5e1607` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-1dd57487-e27e-43e0-9b10-474f7f111476` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-89cecb37-33e0-4caa-a8f2-9ab10e08b1fc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-29e2d0ca-504a-4a98-9254-76304da6d096` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-2d7c9120-38ff-484a-b91b-7ae0f8748d09` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-10c9bd16-94f1-4297-b2cc-bc434582c74f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10c9bd16-94f1-4297-b2cc-bc434582c74f
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5496738ffd","displayName":"QA fa5496738ffd","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-10c9bd16-94f1-4297-b2cc-bc434582c74f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-fa5496738ffd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1a733d3-320d-4543-93af-64dd7feefb00","handle":"qa-fa5496738ffd","displayName":"QA fa5496738ffd","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.884147279Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-98e45773-ac19-4006-898d-cd3d0292e986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98e45773-ac19-4006-898d-cd3d0292e986
Content-Type: application/json

--- request body ---
{"handle":"qa-747299151c29","displayName":"QA 747299151c29","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-98e45773-ac19-4006-898d-cd3d0292e986
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-747299151c29
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4db64186-4f74-44a7-a11e-1e8d1792f236","handle":"qa-747299151c29","displayName":"QA 747299151c29","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.941816577Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-326e7efe-2d89-4be3-a4ff-14fc53feda3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-326e7efe-2d89-4be3-a4ff-14fc53feda3c
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5496738ffd","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-326e7efe-2d89-4be3-a4ff-14fc53feda3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1a733d3-320d-4543-93af-64dd7feefb00"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-74df4aa7-d02c-4a24-b1e2-f2f857b78536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74df4aa7-d02c-4a24-b1e2-f2f857b78536
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-747299151c29","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-74df4aa7-d02c-4a24-b1e2-f2f857b78536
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
Location: /v1/conversations/cnv_f3ab883a-949d-4744-8f30-9930e3f7a07d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f3ab883a-949d-4744-8f30-9930e3f7a07d","subject":"Error contract","status":"open","region":"eu","participants":["qa-fa5496738ffd","qa-747299151c29"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.033429671Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-8a790355-c471-48b0-85da-c4c454a0fea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a790355-c471-48b0-85da-c4c454a0fea2
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5496738ffd","password":"****","ttlSeconds":0}

--- response: 422 in 52 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a790355-c471-48b0-85da-c4c454a0fea2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-8a790355-c471-48b0-85da-c4c454a0fea2","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-67b6df49-618b-4b6b-a549-9ed21e5e1607

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b6df49-618b-4b6b-a549-9ed21e5e1607
Content-Type: application/json

--- request body ---
{"handle":"qa-747299151c29","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-67b6df49-618b-4b6b-a549-9ed21e5e1607
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4db64186-4f74-44a7-a11e-1e8d1792f236"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1dd57487-e27e-43e0-9b10-474f7f111476

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd57487-e27e-43e0-9b10-474f7f111476
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1dd57487-e27e-43e0-9b10-474f7f111476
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
correlation: qa-89cecb37-33e0-4caa-a8f2-9ab10e08b1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89cecb37-33e0-4caa-a8f2-9ab10e08b1fc
Content-Type: application/json

--- request body ---
{"handle":"qa-747299151c29","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89cecb37-33e0-4caa-a8f2-9ab10e08b1fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89cecb37-33e0-4caa-a8f2-9ab10e08b1fc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29e2d0ca-504a-4a98-9254-76304da6d096

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e2d0ca-504a-4a98-9254-76304da6d096
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29e2d0ca-504a-4a98-9254-76304da6d096
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2d7c9120-38ff-484a-b91b-7ae0f8748d09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d7c9120-38ff-484a-b91b-7ae0f8748d09
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5496738ffd","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d7c9120-38ff-484a-b91b-7ae0f8748d09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d7c9120-38ff-484a-b91b-7ae0f8748d09"}
```
