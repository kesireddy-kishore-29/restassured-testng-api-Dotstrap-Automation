# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-90e8f6ba-c7ad-4348-b831-8447102a85c1` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-c60be30b-4735-44cc-9b09-ff562a4961d4` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-501dd5de-f331-4446-8041-89a45219e750` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-0ddfe1d6-b1ab-49e2-a90b-803c6ec63b11` |
| 5 | `POST /v1/auth/token` | 503 | 8 | `qa-66a59bc1-0a7c-46a5-946c-2514fd4f4aa7` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-a7a1eb66-e6ea-4876-8b09-5ed00458385f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-38fa8c17-be9a-4163-9333-02368563a130` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-0390f057-b937-44f9-ad6b-c2b251473cea` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c27f004e-15aa-4ab4-9331-4c424ab7c7b2` |
| 10 | `POST /v1/auth/token` | 401 | 55 | `qa-7bf39869-9bd4-40eb-861e-a0f3c626da5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90e8f6ba-c7ad-4348-b831-8447102a85c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90e8f6ba-c7ad-4348-b831-8447102a85c1
Content-Type: application/json

--- request body ---
{"handle":"qa-3902f3e5a9c6","displayName":"QA 3902f3e5a9c6","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-90e8f6ba-c7ad-4348-b831-8447102a85c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-3902f3e5a9c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b90afbda-9f4c-4761-a1f8-a5bf2c02a044","handle":"qa-3902f3e5a9c6","displayName":"QA 3902f3e5a9c6","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.915154666Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c60be30b-4735-44cc-9b09-ff562a4961d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60be30b-4735-44cc-9b09-ff562a4961d4
Content-Type: application/json

--- request body ---
{"handle":"qa-895543d36556","displayName":"QA 895543d36556","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-c60be30b-4735-44cc-9b09-ff562a4961d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Location: /v1/accounts/qa-895543d36556
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d98cbb4-5638-4738-8e11-8a374abab88d","handle":"qa-895543d36556","displayName":"QA 895543d36556","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.975331477Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-501dd5de-f331-4446-8041-89a45219e750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-501dd5de-f331-4446-8041-89a45219e750
Content-Type: application/json

--- request body ---
{"handle":"qa-3902f3e5a9c6","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-501dd5de-f331-4446-8041-89a45219e750
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b90afbda-9f4c-4761-a1f8-a5bf2c02a044"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0ddfe1d6-b1ab-49e2-a90b-803c6ec63b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ddfe1d6-b1ab-49e2-a90b-803c6ec63b11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-895543d36556","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ddfe1d6-b1ab-49e2-a90b-803c6ec63b11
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
Location: /v1/conversations/cnv_50823121-5a09-4d8f-a365-3ad43722f021
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50823121-5a09-4d8f-a365-3ad43722f021","subject":"Error contract","status":"open","region":"eu","participants":["qa-3902f3e5a9c6","qa-895543d36556"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.059551684Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-66a59bc1-0a7c-46a5-946c-2514fd4f4aa7

--- request headers ---
Accept: application/json
X-Fault-Key: d91e96bb-839b-4421-b47f-9ff23c7d9c5c
X-Fault: unavailable-once
X-Correlation-Id: qa-66a59bc1-0a7c-46a5-946c-2514fd4f4aa7
Content-Type: application/json

--- request body ---
{"handle":"qa-3902f3e5a9c6","password":"****"}

--- response: 503 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66a59bc1-0a7c-46a5-946c-2514fd4f4aa7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-66a59bc1-0a7c-46a5-946c-2514fd4f4aa7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a7a1eb66-e6ea-4876-8b09-5ed00458385f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a1eb66-e6ea-4876-8b09-5ed00458385f
Content-Type: application/json

--- request body ---
{"handle":"qa-895543d36556","password":"****"}

--- response: 200 in 55 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7a1eb66-e6ea-4876-8b09-5ed00458385f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d98cbb4-5638-4738-8e11-8a374abab88d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38fa8c17-be9a-4163-9333-02368563a130

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38fa8c17-be9a-4163-9333-02368563a130
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38fa8c17-be9a-4163-9333-02368563a130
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
correlation: qa-0390f057-b937-44f9-ad6b-c2b251473cea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0390f057-b937-44f9-ad6b-c2b251473cea
Content-Type: application/json

--- request body ---
{"handle":"qa-895543d36556","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0390f057-b937-44f9-ad6b-c2b251473cea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0390f057-b937-44f9-ad6b-c2b251473cea"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c27f004e-15aa-4ab4-9331-4c424ab7c7b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27f004e-15aa-4ab4-9331-4c424ab7c7b2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c27f004e-15aa-4ab4-9331-4c424ab7c7b2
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
correlation: qa-7bf39869-9bd4-40eb-861e-a0f3c626da5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bf39869-9bd4-40eb-861e-a0f3c626da5c
Content-Type: application/json

--- request body ---
{"handle":"qa-3902f3e5a9c6","password":"****"}

--- response: 401 in 55 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bf39869-9bd4-40eb-861e-a0f3c626da5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7bf39869-9bd4-40eb-861e-a0f3c626da5c"}
```
