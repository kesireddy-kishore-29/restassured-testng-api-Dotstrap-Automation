# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-f0937e9b-96e4-49c7-bbe1-4069895cc05c` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-f348701e-de34-4ffc-adb5-c67c7d3ce655` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 8 | `qa-b85fe8ff-5ffc-400b-8a61-7cae47f87654` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-42bed67a-fb51-458e-917c-fe465e1ca064` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-385e8592-5aae-4b41-9945-fb3c60654731` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f0937e9b-96e4-49c7-bbe1-4069895cc05c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0937e9b-96e4-49c7-bbe1-4069895cc05c
Content-Type: application/json

--- request body ---
{"handle":"qa-bc736e29c114","displayName":"QA bc736e29c114","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0937e9b-96e4-49c7-bbe1-4069895cc05c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Location: /v1/accounts/qa-bc736e29c114
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46774325-6f31-4c2d-81ca-d700c7d1cc37","handle":"qa-bc736e29c114","displayName":"QA bc736e29c114","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.525685494Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f348701e-de34-4ffc-adb5-c67c7d3ce655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f348701e-de34-4ffc-adb5-c67c7d3ce655
Content-Type: application/json

--- request body ---
{"handle":"qa-bc736e29c114","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f348701e-de34-4ffc-adb5-c67c7d3ce655
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46774325-6f31-4c2d-81ca-d700c7d1cc37"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-b85fe8ff-5ffc-400b-8a61-7cae47f87654

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85fe8ff-5ffc-400b-8a61-7cae47f87654
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b85fe8ff-5ffc-400b-8a61-7cae47f87654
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-b85fe8ff-5ffc-400b-8a61-7cae47f87654"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42bed67a-fb51-458e-917c-fe465e1ca064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42bed67a-fb51-458e-917c-fe465e1ca064
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42bed67a-fb51-458e-917c-fe465e1ca064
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-385e8592-5aae-4b41-9945-fb3c60654731

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-385e8592-5aae-4b41-9945-fb3c60654731
Content-Type: application/json

--- request body ---
{"handle":"qa-bc736e29c114","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-385e8592-5aae-4b41-9945-fb3c60654731
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-385e8592-5aae-4b41-9945-fb3c60654731"}
```
