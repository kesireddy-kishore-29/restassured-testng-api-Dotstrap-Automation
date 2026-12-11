# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-aee108af-e491-40d3-9bcd-5a90590a4f7d` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-b3c60803-9594-4057-b43d-78294351d954` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-288cbdae-30e6-4dc7-8a5c-874d4eaf7d4a` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-b6bdb5c9-791f-4e29-960b-7ca53e3f9a45` |
| 5 | `POST /v1/accounts` | 400 | 13 | `qa-37fb26ec-9459-435d-8f87-c39635f2c9e3` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-c458e523-635c-4baf-a044-98c28016af2a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e238ff64-3afe-44fc-ab52-eabf42e61d8b` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-5cbce6dc-384d-4b4a-ae61-e749b4f1ef40` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-a65b14a1-5dcf-4a00-8b34-7213ac3d0182` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-bbcd2bb2-2e05-473a-b84b-5d13827d6f46` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aee108af-e491-40d3-9bcd-5a90590a4f7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aee108af-e491-40d3-9bcd-5a90590a4f7d
Content-Type: application/json

--- request body ---
{"handle":"qa-34ba73dc1ec8","displayName":"QA 34ba73dc1ec8","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-aee108af-e491-40d3-9bcd-5a90590a4f7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-34ba73dc1ec8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32526074-e28f-4f28-9ab0-e5ff408886bc","handle":"qa-34ba73dc1ec8","displayName":"QA 34ba73dc1ec8","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.973304081Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b3c60803-9594-4057-b43d-78294351d954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c60803-9594-4057-b43d-78294351d954
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1795426732","displayName":"QA ee1795426732","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3c60803-9594-4057-b43d-78294351d954
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-ee1795426732
X-Served-Region: eu
Content-Length: 181

{"id":"acc_31a0891a-2976-4486-a6ca-e2141f1804c3","handle":"qa-ee1795426732","displayName":"QA ee1795426732","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.033456580Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-288cbdae-30e6-4dc7-8a5c-874d4eaf7d4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-288cbdae-30e6-4dc7-8a5c-874d4eaf7d4a
Content-Type: application/json

--- request body ---
{"handle":"qa-34ba73dc1ec8","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-288cbdae-30e6-4dc7-8a5c-874d4eaf7d4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32526074-e28f-4f28-9ab0-e5ff408886bc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b6bdb5c9-791f-4e29-960b-7ca53e3f9a45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6bdb5c9-791f-4e29-960b-7ca53e3f9a45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ee1795426732","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6bdb5c9-791f-4e29-960b-7ca53e3f9a45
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
Location: /v1/conversations/cnv_c51b15ef-3390-48cb-aab1-7fa102d725cf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c51b15ef-3390-48cb-aab1-7fa102d725cf","subject":"Error contract","status":"open","region":"eu","participants":["qa-34ba73dc1ec8","qa-ee1795426732"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.105670745Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-37fb26ec-9459-435d-8f87-c39635f2c9e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37fb26ec-9459-435d-8f87-c39635f2c9e3
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37fb26ec-9459-435d-8f87-c39635f2c9e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-37fb26ec-9459-435d-8f87-c39635f2c9e3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c458e523-635c-4baf-a044-98c28016af2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c458e523-635c-4baf-a044-98c28016af2a
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1795426732","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c458e523-635c-4baf-a044-98c28016af2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_31a0891a-2976-4486-a6ca-e2141f1804c3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e238ff64-3afe-44fc-ab52-eabf42e61d8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e238ff64-3afe-44fc-ab52-eabf42e61d8b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e238ff64-3afe-44fc-ab52-eabf42e61d8b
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
correlation: qa-5cbce6dc-384d-4b4a-ae61-e749b4f1ef40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cbce6dc-384d-4b4a-ae61-e749b4f1ef40
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1795426732","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cbce6dc-384d-4b4a-ae61-e749b4f1ef40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5cbce6dc-384d-4b4a-ae61-e749b4f1ef40"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a65b14a1-5dcf-4a00-8b34-7213ac3d0182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a65b14a1-5dcf-4a00-8b34-7213ac3d0182
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a65b14a1-5dcf-4a00-8b34-7213ac3d0182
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
correlation: qa-bbcd2bb2-2e05-473a-b84b-5d13827d6f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbcd2bb2-2e05-473a-b84b-5d13827d6f46
Content-Type: application/json

--- request body ---
{"handle":"qa-34ba73dc1ec8","password":"****"}

--- response: 401 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbcd2bb2-2e05-473a-b84b-5d13827d6f46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bbcd2bb2-2e05-473a-b84b-5d13827d6f46"}
```
