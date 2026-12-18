# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-f593c703-8f65-425d-a1a8-895d0df783fe` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-81372c2e-8d9a-4221-a9d4-b59bea52bd64` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-0d3953ba-98bc-4862-a2a8-5922755eb015` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-87a378ef-fb9b-49dd-a119-7b6f3a86786d` |
| 5 | `GET /v1/credits/ledger` | 503 | 19 | `qa-238e9854-df16-44b4-b5af-3ff50987d06a` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-c589ed89-96af-4130-90f5-01ab9398e5a5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7e62be63-49f6-4559-b061-7688ce7e92a6` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-1a906f15-e8cc-4d8e-960c-e04888af9965` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-0db7c0a4-23ae-41eb-beaf-83de3ddeb026` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a7a7a0aa-857b-4502-9817-4d23db3a6697` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f593c703-8f65-425d-a1a8-895d0df783fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f593c703-8f65-425d-a1a8-895d0df783fe
Content-Type: application/json

--- request body ---
{"handle":"qa-bc941edf69c5","displayName":"QA bc941edf69c5","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-f593c703-8f65-425d-a1a8-895d0df783fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Location: /v1/accounts/qa-bc941edf69c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5840dece-fb2d-486a-a589-54e3ef291eab","handle":"qa-bc941edf69c5","displayName":"QA bc941edf69c5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.828307651Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-81372c2e-8d9a-4221-a9d4-b59bea52bd64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81372c2e-8d9a-4221-a9d4-b59bea52bd64
Content-Type: application/json

--- request body ---
{"handle":"qa-582e8f8b5557","displayName":"QA 582e8f8b5557","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-81372c2e-8d9a-4221-a9d4-b59bea52bd64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Location: /v1/accounts/qa-582e8f8b5557
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68959068-621e-403a-8196-f8a1b9154b30","handle":"qa-582e8f8b5557","displayName":"QA 582e8f8b5557","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.860453586Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0d3953ba-98bc-4862-a2a8-5922755eb015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d3953ba-98bc-4862-a2a8-5922755eb015
Content-Type: application/json

--- request body ---
{"handle":"qa-bc941edf69c5","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d3953ba-98bc-4862-a2a8-5922755eb015
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5840dece-fb2d-486a-a589-54e3ef291eab"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-87a378ef-fb9b-49dd-a119-7b6f3a86786d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a378ef-fb9b-49dd-a119-7b6f3a86786d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-582e8f8b5557","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-87a378ef-fb9b-49dd-a119-7b6f3a86786d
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
Location: /v1/conversations/cnv_0876545b-2eed-4e42-99a3-8aeb616ab721
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0876545b-2eed-4e42-99a3-8aeb616ab721","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc941edf69c5","qa-582e8f8b5557"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.936004429Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-238e9854-df16-44b4-b5af-3ff50987d06a

--- request headers ---
Accept: application/json
X-Fault-Key: 7cca6f8c-dd8d-4654-885d-1aab024b769a
X-Fault: unavailable-once
X-Correlation-Id: qa-238e9854-df16-44b4-b5af-3ff50987d06a
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-238e9854-df16-44b4-b5af-3ff50987d06a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-238e9854-df16-44b4-b5af-3ff50987d06a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c589ed89-96af-4130-90f5-01ab9398e5a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c589ed89-96af-4130-90f5-01ab9398e5a5
Content-Type: application/json

--- request body ---
{"handle":"qa-582e8f8b5557","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c589ed89-96af-4130-90f5-01ab9398e5a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68959068-621e-403a-8196-f8a1b9154b30"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e62be63-49f6-4559-b061-7688ce7e92a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e62be63-49f6-4559-b061-7688ce7e92a6
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e62be63-49f6-4559-b061-7688ce7e92a6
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
correlation: qa-1a906f15-e8cc-4d8e-960c-e04888af9965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a906f15-e8cc-4d8e-960c-e04888af9965
Content-Type: application/json

--- request body ---
{"handle":"qa-582e8f8b5557","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a906f15-e8cc-4d8e-960c-e04888af9965
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1a906f15-e8cc-4d8e-960c-e04888af9965"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0db7c0a4-23ae-41eb-beaf-83de3ddeb026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db7c0a4-23ae-41eb-beaf-83de3ddeb026
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0db7c0a4-23ae-41eb-beaf-83de3ddeb026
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
correlation: qa-a7a7a0aa-857b-4502-9817-4d23db3a6697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a7a0aa-857b-4502-9817-4d23db3a6697
Content-Type: application/json

--- request body ---
{"handle":"qa-bc941edf69c5","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7a7a0aa-857b-4502-9817-4d23db3a6697
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7a7a0aa-857b-4502-9817-4d23db3a6697"}
```
