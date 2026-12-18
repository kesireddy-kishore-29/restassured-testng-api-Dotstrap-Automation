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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-31e86be1-e4e2-496e-abf3-92bfa72eba33` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-fb832489-ff3a-4f8e-9329-b28fe2b34a25` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-90158b9c-3dd5-4f75-b71f-726728c551bf` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-ece7f003-4109-408d-8742-1e04f8026e39` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 18 | `qa-f24a43e1-59cc-4afc-9176-a98170d4792e` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-9082e0b1-ffdd-4bfb-afb7-d29659e5c37f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2808651c-f3b1-444e-ad55-7b8383ba44e9` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-b1d0c0ab-e5a6-4bef-b4bf-a5d8be9efc63` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-826d8071-b33d-46e8-8475-874a5156e514` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-eac117e9-ea88-45a3-9618-7a7a977248e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-31e86be1-e4e2-496e-abf3-92bfa72eba33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e86be1-e4e2-496e-abf3-92bfa72eba33
Content-Type: application/json

--- request body ---
{"handle":"qa-75face72468f","displayName":"QA 75face72468f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e86be1-e4e2-496e-abf3-92bfa72eba33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Location: /v1/accounts/qa-75face72468f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e6029b5-5116-4a91-83d8-716c9f57e9b5","handle":"qa-75face72468f","displayName":"QA 75face72468f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.413312821Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fb832489-ff3a-4f8e-9329-b28fe2b34a25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb832489-ff3a-4f8e-9329-b28fe2b34a25
Content-Type: application/json

--- request body ---
{"handle":"qa-95115ede6cc4","displayName":"QA 95115ede6cc4","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb832489-ff3a-4f8e-9329-b28fe2b34a25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Location: /v1/accounts/qa-95115ede6cc4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92403853-5113-4da6-9e2a-4cedef445c5f","handle":"qa-95115ede6cc4","displayName":"QA 95115ede6cc4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.449732535Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-90158b9c-3dd5-4f75-b71f-726728c551bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90158b9c-3dd5-4f75-b71f-726728c551bf
Content-Type: application/json

--- request body ---
{"handle":"qa-75face72468f","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-90158b9c-3dd5-4f75-b71f-726728c551bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e6029b5-5116-4a91-83d8-716c9f57e9b5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ece7f003-4109-408d-8742-1e04f8026e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ece7f003-4109-408d-8742-1e04f8026e39
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-95115ede6cc4","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ece7f003-4109-408d-8742-1e04f8026e39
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
Location: /v1/conversations/cnv_90a0a10d-9a08-44a3-b56a-46a611371839
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_90a0a10d-9a08-44a3-b56a-46a611371839","subject":"Error contract","status":"open","region":"eu","participants":["qa-75face72468f","qa-95115ede6cc4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.535077595Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_90a0a10d-9a08-44a3-b56a-46a611371839/read
correlation: qa-f24a43e1-59cc-4afc-9176-a98170d4792e

--- request headers ---
Accept: application/json
X-Fault-Key: fe9f3dc5-5e95-426c-acfa-a9cc3a6810ab
X-Fault: unavailable-once
X-Correlation-Id: qa-f24a43e1-59cc-4afc-9176-a98170d4792e
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f24a43e1-59cc-4afc-9176-a98170d4792e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_90a0a10d-9a08-44a3-b56a-46a611371839/read","correlationId":"qa-f24a43e1-59cc-4afc-9176-a98170d4792e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9082e0b1-ffdd-4bfb-afb7-d29659e5c37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9082e0b1-ffdd-4bfb-afb7-d29659e5c37f
Content-Type: application/json

--- request body ---
{"handle":"qa-95115ede6cc4","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9082e0b1-ffdd-4bfb-afb7-d29659e5c37f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92403853-5113-4da6-9e2a-4cedef445c5f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2808651c-f3b1-444e-ad55-7b8383ba44e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2808651c-f3b1-444e-ad55-7b8383ba44e9
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2808651c-f3b1-444e-ad55-7b8383ba44e9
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
correlation: qa-b1d0c0ab-e5a6-4bef-b4bf-a5d8be9efc63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d0c0ab-e5a6-4bef-b4bf-a5d8be9efc63
Content-Type: application/json

--- request body ---
{"handle":"qa-95115ede6cc4","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1d0c0ab-e5a6-4bef-b4bf-a5d8be9efc63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1d0c0ab-e5a6-4bef-b4bf-a5d8be9efc63"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-826d8071-b33d-46e8-8475-874a5156e514

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-826d8071-b33d-46e8-8475-874a5156e514
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-826d8071-b33d-46e8-8475-874a5156e514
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
correlation: qa-eac117e9-ea88-45a3-9618-7a7a977248e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eac117e9-ea88-45a3-9618-7a7a977248e0
Content-Type: application/json

--- request body ---
{"handle":"qa-75face72468f","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eac117e9-ea88-45a3-9618-7a7a977248e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eac117e9-ea88-45a3-9618-7a7a977248e0"}
```
