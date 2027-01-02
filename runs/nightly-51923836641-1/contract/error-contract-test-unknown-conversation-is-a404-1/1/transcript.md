# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-3231635a-fedb-4d13-982e-1d38f3339bcf` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-ffeffeb6-485b-4ca5-abd5-346208410ed9` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 11 | `qa-f9e41e66-666c-4316-8189-d4a5d378015d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-445c53ff-b755-458d-a644-e43440e7251b` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-80d8e4d5-9643-4cc3-ac5e-a65a3db66114` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3231635a-fedb-4d13-982e-1d38f3339bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3231635a-fedb-4d13-982e-1d38f3339bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-fac8d4c9d508","displayName":"QA fac8d4c9d508","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3231635a-fedb-4d13-982e-1d38f3339bcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Location: /v1/accounts/qa-fac8d4c9d508
X-Served-Region: eu
Content-Length: 181

{"id":"acc_de630023-5b1d-4759-b32f-d394923b637e","handle":"qa-fac8d4c9d508","displayName":"QA fac8d4c9d508","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.902936709Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ffeffeb6-485b-4ca5-abd5-346208410ed9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffeffeb6-485b-4ca5-abd5-346208410ed9
Content-Type: application/json

--- request body ---
{"handle":"qa-fac8d4c9d508","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffeffeb6-485b-4ca5-abd5-346208410ed9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de630023-5b1d-4759-b32f-d394923b637e"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-f9e41e66-666c-4316-8189-d4a5d378015d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e41e66-666c-4316-8189-d4a5d378015d
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9e41e66-666c-4316-8189-d4a5d378015d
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-f9e41e66-666c-4316-8189-d4a5d378015d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-445c53ff-b755-458d-a644-e43440e7251b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-445c53ff-b755-458d-a644-e43440e7251b
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-445c53ff-b755-458d-a644-e43440e7251b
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
correlation: qa-80d8e4d5-9643-4cc3-ac5e-a65a3db66114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80d8e4d5-9643-4cc3-ac5e-a65a3db66114
Content-Type: application/json

--- request body ---
{"handle":"qa-fac8d4c9d508","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80d8e4d5-9643-4cc3-ac5e-a65a3db66114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80d8e4d5-9643-4cc3-ac5e-a65a3db66114"}
```
