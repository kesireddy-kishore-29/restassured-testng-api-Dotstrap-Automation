# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-1abcc8e0-9b16-4fa5-b054-7d7255499be0` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-b1ac83af-fb74-4dc5-b730-40877feff972` |
| 3 | `GET /v1/conversations/{id}` | 404 | 27 | `qa-eff78aab-9352-4287-b5c6-6a864ffb0e2a` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 14 | `qa-16781574-d02b-484b-9f1f-af8a15083787` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-693384a7-ebc4-495b-b159-4b3e72ec44f4` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-f48bc465-4537-4f87-94dd-4fef7f325dd9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1abcc8e0-9b16-4fa5-b054-7d7255499be0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1abcc8e0-9b16-4fa5-b054-7d7255499be0
Content-Type: application/json

--- request body ---
{"handle":"qa-4d1715deb99b","displayName":"QA 4d1715deb99b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1abcc8e0-9b16-4fa5-b054-7d7255499be0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-4d1715deb99b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d27729f-47ea-4fb4-bb05-9bf3011b6a1a","handle":"qa-4d1715deb99b","displayName":"QA 4d1715deb99b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.202986550Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b1ac83af-fb74-4dc5-b730-40877feff972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1ac83af-fb74-4dc5-b730-40877feff972
Content-Type: application/json

--- request body ---
{"handle":"qa-4d1715deb99b","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1ac83af-fb74-4dc5-b730-40877feff972
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d27729f-47ea-4fb4-bb05-9bf3011b6a1a"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-eff78aab-9352-4287-b5c6-6a864ffb0e2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eff78aab-9352-4287-b5c6-6a864ffb0e2a
Content-Type: application/json

--- response: 404 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eff78aab-9352-4287-b5c6-6a864ffb0e2a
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-eff78aab-9352-4287-b5c6-6a864ffb0e2a"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-16781574-d02b-484b-9f1f-af8a15083787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16781574-d02b-484b-9f1f-af8a15083787
Content-Type: application/json

--- response: 404 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16781574-d02b-484b-9f1f-af8a15083787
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-16781574-d02b-484b-9f1f-af8a15083787"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-693384a7-ebc4-495b-b159-4b3e72ec44f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693384a7-ebc4-495b-b159-4b3e72ec44f4
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-693384a7-ebc4-495b-b159-4b3e72ec44f4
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f48bc465-4537-4f87-94dd-4fef7f325dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f48bc465-4537-4f87-94dd-4fef7f325dd9
Content-Type: application/json

--- request body ---
{"handle":"qa-4d1715deb99b","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f48bc465-4537-4f87-94dd-4fef7f325dd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f48bc465-4537-4f87-94dd-4fef7f325dd9"}
```
