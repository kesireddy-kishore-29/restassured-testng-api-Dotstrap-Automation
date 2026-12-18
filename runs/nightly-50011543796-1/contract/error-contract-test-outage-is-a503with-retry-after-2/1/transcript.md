# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 524 | `qa-dc8dba16-0550-47cc-9f1a-67f6f8ddcde1` |
| 2 | `POST /v1/accounts` | 201 | 70 | `qa-f1a165e5-dc53-4a1e-961a-c0e8eb10485a` |
| 3 | `POST /v1/auth/token` | 200 | 67 | `qa-6aa7a3ea-1550-406e-a41e-315303f4507b` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-6de22bdb-746d-483a-a2a9-bc353843228a` |
| 5 | `GET /v1/accounts/me` | 503 | 41 | `qa-612f2b2b-9f92-4507-96d9-6b39b7a0cd63` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-9b1a60b1-3e00-4602-b60f-66e30e1bb98d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-6a8159a0-3d86-4476-8ef9-2c32759e0766` |
| 8 | `POST /v1/auth/token` | 401 | 58 | `qa-d651e414-a2d1-4635-9a31-82c053f51ba3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-25796805-41f0-45dd-ad2d-83f82376e147` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-7d7452cf-863d-4ad5-9b90-0bf86f1f8540` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc8dba16-0550-47cc-9f1a-67f6f8ddcde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc8dba16-0550-47cc-9f1a-67f6f8ddcde1
Content-Type: application/json

--- request body ---
{"handle":"qa-75bc4fa8c739","displayName":"QA 75bc4fa8c739","password":"****","region":"eu"}

--- response: 201 in 524 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc8dba16-0550-47cc-9f1a-67f6f8ddcde1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-75bc4fa8c739
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf5afa62-a769-41a0-8daf-2eea47d0e337","handle":"qa-75bc4fa8c739","displayName":"QA 75bc4fa8c739","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.045527109Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f1a165e5-dc53-4a1e-961a-c0e8eb10485a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1a165e5-dc53-4a1e-961a-c0e8eb10485a
Content-Type: application/json

--- request body ---
{"handle":"qa-052a262ada76","displayName":"QA 052a262ada76","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1a165e5-dc53-4a1e-961a-c0e8eb10485a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-052a262ada76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac7b8a41-73b0-4118-9792-509bbf3e44d4","handle":"qa-052a262ada76","displayName":"QA 052a262ada76","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.808282302Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6aa7a3ea-1550-406e-a41e-315303f4507b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aa7a3ea-1550-406e-a41e-315303f4507b
Content-Type: application/json

--- request body ---
{"handle":"qa-75bc4fa8c739","password":"****"}

--- response: 200 in 67 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aa7a3ea-1550-406e-a41e-315303f4507b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf5afa62-a769-41a0-8daf-2eea47d0e337"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6de22bdb-746d-483a-a2a9-bc353843228a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de22bdb-746d-483a-a2a9-bc353843228a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-052a262ada76","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-6de22bdb-746d-483a-a2a9-bc353843228a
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
Location: /v1/conversations/cnv_1cf5f94b-d603-4941-9029-789d44865427
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1cf5f94b-d603-4941-9029-789d44865427","subject":"Error contract","status":"open","region":"eu","participants":["qa-75bc4fa8c739","qa-052a262ada76"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.045758760Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-612f2b2b-9f92-4507-96d9-6b39b7a0cd63

--- request headers ---
Accept: application/json
X-Fault-Key: 6b623f9c-2be7-4dd0-8978-ad138fce0746
X-Fault: unavailable-once
X-Correlation-Id: qa-612f2b2b-9f92-4507-96d9-6b39b7a0cd63
Content-Type: application/json

--- response: 503 in 41 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-612f2b2b-9f92-4507-96d9-6b39b7a0cd63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-612f2b2b-9f92-4507-96d9-6b39b7a0cd63"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9b1a60b1-3e00-4602-b60f-66e30e1bb98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1a60b1-3e00-4602-b60f-66e30e1bb98d
Content-Type: application/json

--- request body ---
{"handle":"qa-052a262ada76","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1a60b1-3e00-4602-b60f-66e30e1bb98d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac7b8a41-73b0-4118-9792-509bbf3e44d4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a8159a0-3d86-4476-8ef9-2c32759e0766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8159a0-3d86-4476-8ef9-2c32759e0766
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a8159a0-3d86-4476-8ef9-2c32759e0766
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
correlation: qa-d651e414-a2d1-4635-9a31-82c053f51ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d651e414-a2d1-4635-9a31-82c053f51ba3
Content-Type: application/json

--- request body ---
{"handle":"qa-052a262ada76","password":"****"}

--- response: 401 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d651e414-a2d1-4635-9a31-82c053f51ba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d651e414-a2d1-4635-9a31-82c053f51ba3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25796805-41f0-45dd-ad2d-83f82376e147

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25796805-41f0-45dd-ad2d-83f82376e147
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25796805-41f0-45dd-ad2d-83f82376e147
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
correlation: qa-7d7452cf-863d-4ad5-9b90-0bf86f1f8540

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d7452cf-863d-4ad5-9b90-0bf86f1f8540
Content-Type: application/json

--- request body ---
{"handle":"qa-75bc4fa8c739","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d7452cf-863d-4ad5-9b90-0bf86f1f8540
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d7452cf-863d-4ad5-9b90-0bf86f1f8540"}
```
