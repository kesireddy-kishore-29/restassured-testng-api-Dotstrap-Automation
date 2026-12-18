# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-e6490bdb-b91e-4b65-ae44-129c6f9988ac` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-3912bd35-56dd-47bf-813a-e64770a22639` |
| 3 | `GET /v1/conversations/{id}` | 404 | 8 | `qa-badfe325-9d55-4f86-b5a7-f787fd05ddbd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-85663162-b298-4859-973f-89e4a6037cd7` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-43ede924-9b7b-4300-b34d-27d8739fc672` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6490bdb-b91e-4b65-ae44-129c6f9988ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6490bdb-b91e-4b65-ae44-129c6f9988ac
Content-Type: application/json

--- request body ---
{"handle":"qa-f251439a61fa","displayName":"QA f251439a61fa","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6490bdb-b91e-4b65-ae44-129c6f9988ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Location: /v1/accounts/qa-f251439a61fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e14d1d76-1993-409c-8046-facbe8440d6e","handle":"qa-f251439a61fa","displayName":"QA f251439a61fa","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.184989580Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3912bd35-56dd-47bf-813a-e64770a22639

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3912bd35-56dd-47bf-813a-e64770a22639
Content-Type: application/json

--- request body ---
{"handle":"qa-f251439a61fa","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3912bd35-56dd-47bf-813a-e64770a22639
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e14d1d76-1993-409c-8046-facbe8440d6e"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-badfe325-9d55-4f86-b5a7-f787fd05ddbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-badfe325-9d55-4f86-b5a7-f787fd05ddbd
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-badfe325-9d55-4f86-b5a7-f787fd05ddbd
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-badfe325-9d55-4f86-b5a7-f787fd05ddbd"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85663162-b298-4859-973f-89e4a6037cd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85663162-b298-4859-973f-89e4a6037cd7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85663162-b298-4859-973f-89e4a6037cd7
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
correlation: qa-43ede924-9b7b-4300-b34d-27d8739fc672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43ede924-9b7b-4300-b34d-27d8739fc672
Content-Type: application/json

--- request body ---
{"handle":"qa-f251439a61fa","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43ede924-9b7b-4300-b34d-27d8739fc672
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43ede924-9b7b-4300-b34d-27d8739fc672"}
```
