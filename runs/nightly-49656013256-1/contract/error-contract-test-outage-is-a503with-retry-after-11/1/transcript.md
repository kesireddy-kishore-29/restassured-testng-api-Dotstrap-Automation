# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-0484cae3-a6d3-4f43-80a7-e339975c5f64` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-be8f3f52-3f78-4e1b-9008-d6a1abe390e6` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-2e23c450-04e2-4d6a-8763-d6da349b2467` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-1ead201f-db8e-4c00-a0ac-9af5029cd82d` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 34 | `qa-48ead718-93dc-4a59-bfcf-8c0b85c60a17` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-1b3b0823-094e-420d-a06d-3a810e109778` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-a3e06226-8e14-4234-9b07-bcec5a11ffe6` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-db2d56e4-81f0-41e3-8322-ee75f708d207` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-73ff9530-4743-4717-988c-8a2be46656f3` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-8182ed10-a930-49d7-bb55-46f7abdd2798` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0484cae3-a6d3-4f43-80a7-e339975c5f64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0484cae3-a6d3-4f43-80a7-e339975c5f64
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a1d044f0fe","displayName":"QA f9a1d044f0fe","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-0484cae3-a6d3-4f43-80a7-e339975c5f64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Location: /v1/accounts/qa-f9a1d044f0fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51e2d659-38c7-4edb-ab8f-52d46f62f81d","handle":"qa-f9a1d044f0fe","displayName":"QA f9a1d044f0fe","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.094994991Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-be8f3f52-3f78-4e1b-9008-d6a1abe390e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be8f3f52-3f78-4e1b-9008-d6a1abe390e6
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e028130aa1","displayName":"QA b0e028130aa1","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-be8f3f52-3f78-4e1b-9008-d6a1abe390e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Location: /v1/accounts/qa-b0e028130aa1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5531b357-cb5b-4978-b4a3-ccb8b1a63567","handle":"qa-b0e028130aa1","displayName":"QA b0e028130aa1","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.164764350Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2e23c450-04e2-4d6a-8763-d6da349b2467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e23c450-04e2-4d6a-8763-d6da349b2467
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a1d044f0fe","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e23c450-04e2-4d6a-8763-d6da349b2467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51e2d659-38c7-4edb-ab8f-52d46f62f81d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1ead201f-db8e-4c00-a0ac-9af5029cd82d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ead201f-db8e-4c00-a0ac-9af5029cd82d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0e028130aa1","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ead201f-db8e-4c00-a0ac-9af5029cd82d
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
Location: /v1/conversations/cnv_1dc856ae-b370-4d4a-82a6-2edd245adb31
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1dc856ae-b370-4d4a-82a6-2edd245adb31","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9a1d044f0fe","qa-b0e028130aa1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.251139509Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1dc856ae-b370-4d4a-82a6-2edd245adb31/read
correlation: qa-48ead718-93dc-4a59-bfcf-8c0b85c60a17

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 44a80e73-f530-42aa-9821-f1ab09fb0b37
X-Correlation-Id: qa-48ead718-93dc-4a59-bfcf-8c0b85c60a17
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48ead718-93dc-4a59-bfcf-8c0b85c60a17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1dc856ae-b370-4d4a-82a6-2edd245adb31/read","correlationId":"qa-48ead718-93dc-4a59-bfcf-8c0b85c60a17"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1b3b0823-094e-420d-a06d-3a810e109778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3b0823-094e-420d-a06d-3a810e109778
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e028130aa1","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b3b0823-094e-420d-a06d-3a810e109778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5531b357-cb5b-4978-b4a3-ccb8b1a63567"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a3e06226-8e14-4234-9b07-bcec5a11ffe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e06226-8e14-4234-9b07-bcec5a11ffe6
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a3e06226-8e14-4234-9b07-bcec5a11ffe6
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
correlation: qa-db2d56e4-81f0-41e3-8322-ee75f708d207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2d56e4-81f0-41e3-8322-ee75f708d207
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e028130aa1","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db2d56e4-81f0-41e3-8322-ee75f708d207
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db2d56e4-81f0-41e3-8322-ee75f708d207"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73ff9530-4743-4717-988c-8a2be46656f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73ff9530-4743-4717-988c-8a2be46656f3
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73ff9530-4743-4717-988c-8a2be46656f3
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
correlation: qa-8182ed10-a930-49d7-bb55-46f7abdd2798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8182ed10-a930-49d7-bb55-46f7abdd2798
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a1d044f0fe","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8182ed10-a930-49d7-bb55-46f7abdd2798
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8182ed10-a930-49d7-bb55-46f7abdd2798"}
```
