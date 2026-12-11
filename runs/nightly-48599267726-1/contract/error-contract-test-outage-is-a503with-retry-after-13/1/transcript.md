# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-134c53c6-64b0-4bd6-a74c-6321591f3ff2` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-dbe3be1e-08a4-4225-b22a-c36f86bf2aea` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-919b1234-26e1-4e57-bd2b-a52a896b1d5b` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-0e2cb5b0-5869-493e-ae96-9f252fb14c4b` |
| 5 | `GET /v1/credits/balance` | 503 | 41 | `qa-292f0bf0-5d0e-43ee-b6d7-14b037eb7635` |
| 6 | `POST /v1/auth/token` | 200 | 69 | `qa-edf8ef17-a520-437a-9b83-ec416afd27fa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-45479739-40a7-43fb-a0a6-55f82ab6bd20` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-afa714ad-b05a-436b-9695-a8b47d4e6705` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b84e380d-ac36-49dc-84b9-57c2b6d4facc` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-2c98bed2-c533-4dba-a248-a5d6627424dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-134c53c6-64b0-4bd6-a74c-6321591f3ff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134c53c6-64b0-4bd6-a74c-6321591f3ff2
Content-Type: application/json

--- request body ---
{"handle":"qa-20a07493dc8c","displayName":"QA 20a07493dc8c","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-134c53c6-64b0-4bd6-a74c-6321591f3ff2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Location: /v1/accounts/qa-20a07493dc8c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77b6932d-36c8-4ef2-a54f-f1d67d030e0d","handle":"qa-20a07493dc8c","displayName":"QA 20a07493dc8c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.556085086Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dbe3be1e-08a4-4225-b22a-c36f86bf2aea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbe3be1e-08a4-4225-b22a-c36f86bf2aea
Content-Type: application/json

--- request body ---
{"handle":"qa-e665b1a073ee","displayName":"QA e665b1a073ee","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbe3be1e-08a4-4225-b22a-c36f86bf2aea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Location: /v1/accounts/qa-e665b1a073ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_83740cd0-3be5-4491-9935-184851559ec2","handle":"qa-e665b1a073ee","displayName":"QA e665b1a073ee","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.596688161Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-919b1234-26e1-4e57-bd2b-a52a896b1d5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-919b1234-26e1-4e57-bd2b-a52a896b1d5b
Content-Type: application/json

--- request body ---
{"handle":"qa-20a07493dc8c","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-919b1234-26e1-4e57-bd2b-a52a896b1d5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77b6932d-36c8-4ef2-a54f-f1d67d030e0d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0e2cb5b0-5869-493e-ae96-9f252fb14c4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e2cb5b0-5869-493e-ae96-9f252fb14c4b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e665b1a073ee","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e2cb5b0-5869-493e-ae96-9f252fb14c4b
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
Location: /v1/conversations/cnv_b2242ec2-20b8-479a-b11b-b256d43aae4e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b2242ec2-20b8-479a-b11b-b256d43aae4e","subject":"Error contract","status":"open","region":"eu","participants":["qa-20a07493dc8c","qa-e665b1a073ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.672729188Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-292f0bf0-5d0e-43ee-b6d7-14b037eb7635

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 17216a6d-3b4d-459e-bffb-5b2518591586
X-Correlation-Id: qa-292f0bf0-5d0e-43ee-b6d7-14b037eb7635
Content-Type: application/json

--- response: 503 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-292f0bf0-5d0e-43ee-b6d7-14b037eb7635
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-292f0bf0-5d0e-43ee-b6d7-14b037eb7635"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-edf8ef17-a520-437a-9b83-ec416afd27fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf8ef17-a520-437a-9b83-ec416afd27fa
Content-Type: application/json

--- request body ---
{"handle":"qa-e665b1a073ee","password":"****"}

--- response: 200 in 69 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-edf8ef17-a520-437a-9b83-ec416afd27fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_83740cd0-3be5-4491-9935-184851559ec2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45479739-40a7-43fb-a0a6-55f82ab6bd20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45479739-40a7-43fb-a0a6-55f82ab6bd20
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45479739-40a7-43fb-a0a6-55f82ab6bd20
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
correlation: qa-afa714ad-b05a-436b-9695-a8b47d4e6705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afa714ad-b05a-436b-9695-a8b47d4e6705
Content-Type: application/json

--- request body ---
{"handle":"qa-e665b1a073ee","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afa714ad-b05a-436b-9695-a8b47d4e6705
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afa714ad-b05a-436b-9695-a8b47d4e6705"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b84e380d-ac36-49dc-84b9-57c2b6d4facc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84e380d-ac36-49dc-84b9-57c2b6d4facc
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b84e380d-ac36-49dc-84b9-57c2b6d4facc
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2c98bed2-c533-4dba-a248-a5d6627424dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c98bed2-c533-4dba-a248-a5d6627424dc
Content-Type: application/json

--- request body ---
{"handle":"qa-20a07493dc8c","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c98bed2-c533-4dba-a248-a5d6627424dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c98bed2-c533-4dba-a248-a5d6627424dc"}
```
