# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-b1ed6f68-f3ee-4434-9851-9bdc04487a84` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-a48e52e5-08c3-4a8c-9ad9-b9108e91f2e2` |
| 3 | `POST /v1/accounts` | 201 | 24 | `qa-9400980c-2e58-4562-84d1-2ecc98c911cf` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-31bd26d2-7769-45d3-abd0-dd061b693a9c` |
| 5 | `POST /v1/conversations` | 201 | 13 | `qa-a853b14b-c58e-4a49-a9b7-70ea679b4846` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-0d0ca5c3-aabe-48af-a7a6-50260447c6d8` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-a3b001fe-89ad-45ac-9f63-64ede2cadf86` |
| 8 | `DELETE /v1/accounts/me` | 204 | 58 | `qa-06a19f65-674b-420c-a318-cc43d6a03b4b` |
| 9 | `POST /v1/auth/token` | 401 | 52 | `qa-12d9a167-5282-49a4-87f5-4443de30ecd3` |
| 10 | `POST /v1/auth/token` | 200 | 33 | `qa-d473a355-5419-403c-8e15-ac3a93e75324` |
| 11 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-655502d8-cd50-43db-a6d7-79f6f17116a1` |
| 12 | `POST /v1/auth/token` | 401 | 9 | `qa-c314a30e-8b60-4129-8a04-5bec0f30c179` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-fea11fee-1244-432f-b749-307db0bc5a0c` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-33faafae-b4de-4176-816e-59a3ec745ba1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1ed6f68-f3ee-4434-9851-9bdc04487a84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1ed6f68-f3ee-4434-9851-9bdc04487a84
Content-Type: application/json

--- request body ---
{"handle":"qa-ac180a8d91b4","displayName":"QA ac180a8d91b4","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1ed6f68-f3ee-4434-9851-9bdc04487a84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Location: /v1/accounts/qa-ac180a8d91b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef78fa93-632c-482f-a42a-6b3d3b018f13","handle":"qa-ac180a8d91b4","displayName":"QA ac180a8d91b4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.445300542Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a48e52e5-08c3-4a8c-9ad9-b9108e91f2e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a48e52e5-08c3-4a8c-9ad9-b9108e91f2e2
Content-Type: application/json

--- request body ---
{"handle":"qa-df6d6e4853e7","displayName":"QA df6d6e4853e7","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a48e52e5-08c3-4a8c-9ad9-b9108e91f2e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Location: /v1/accounts/qa-df6d6e4853e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc2e9846-c010-41a7-b67b-003d6eb54763","handle":"qa-df6d6e4853e7","displayName":"QA df6d6e4853e7","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.493241829Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9400980c-2e58-4562-84d1-2ecc98c911cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9400980c-2e58-4562-84d1-2ecc98c911cf
Content-Type: application/json

--- request body ---
{"handle":"qa-138da5931a7f","displayName":"QA 138da5931a7f","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-9400980c-2e58-4562-84d1-2ecc98c911cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Location: /v1/accounts/qa-138da5931a7f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22c8bf26-57a3-47c4-8c0c-490331db4343","handle":"qa-138da5931a7f","displayName":"QA 138da5931a7f","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.520633534Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-31bd26d2-7769-45d3-abd0-dd061b693a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31bd26d2-7769-45d3-abd0-dd061b693a9c
Content-Type: application/json

--- request body ---
{"handle":"qa-ac180a8d91b4","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-31bd26d2-7769-45d3-abd0-dd061b693a9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef78fa93-632c-482f-a42a-6b3d3b018f13"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a853b14b-c58e-4a49-a9b7-70ea679b4846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a853b14b-c58e-4a49-a9b7-70ea679b4846
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-df6d6e4853e7","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a853b14b-c58e-4a49-a9b7-70ea679b4846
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
Location: /v1/conversations/cnv_26a0bfff-8192-494c-b6cf-fc3b559e319a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_26a0bfff-8192-494c-b6cf-fc3b559e319a","subject":"Error contract","status":"open","region":"eu","participants":["qa-ac180a8d91b4","qa-df6d6e4853e7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.580490907Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0d0ca5c3-aabe-48af-a7a6-50260447c6d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d0ca5c3-aabe-48af-a7a6-50260447c6d8
Content-Type: application/json

--- request body ---
{"handle":"qa-138da5931a7f","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d0ca5c3-aabe-48af-a7a6-50260447c6d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22c8bf26-57a3-47c4-8c0c-490331db4343"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_26a0bfff-8192-494c-b6cf-fc3b559e319a/messages
correlation: qa-a3b001fe-89ad-45ac-9f63-64ede2cadf86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3b001fe-89ad-45ac-9f63-64ede2cadf86
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3b001fe-89ad-45ac-9f63-64ede2cadf86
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_26a0bfff-8192-494c-b6cf-fc3b559e319a/messages","correlationId":"qa-a3b001fe-89ad-45ac-9f63-64ede2cadf86"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06a19f65-674b-420c-a318-cc43d6a03b4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06a19f65-674b-420c-a318-cc43d6a03b4b
Content-Type: application/json

--- response: 204 in 58 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06a19f65-674b-420c-a318-cc43d6a03b4b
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-12d9a167-5282-49a4-87f5-4443de30ecd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12d9a167-5282-49a4-87f5-4443de30ecd3
Content-Type: application/json

--- request body ---
{"handle":"qa-138da5931a7f","password":"****"}

--- response: 401 in 52 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12d9a167-5282-49a4-87f5-4443de30ecd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12d9a167-5282-49a4-87f5-4443de30ecd3"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d473a355-5419-403c-8e15-ac3a93e75324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d473a355-5419-403c-8e15-ac3a93e75324
Content-Type: application/json

--- request body ---
{"handle":"qa-df6d6e4853e7","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d473a355-5419-403c-8e15-ac3a93e75324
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc2e9846-c010-41a7-b67b-003d6eb54763"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-655502d8-cd50-43db-a6d7-79f6f17116a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655502d8-cd50-43db-a6d7-79f6f17116a1
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-655502d8-cd50-43db-a6d7-79f6f17116a1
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c314a30e-8b60-4129-8a04-5bec0f30c179

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c314a30e-8b60-4129-8a04-5bec0f30c179
Content-Type: application/json

--- request body ---
{"handle":"qa-df6d6e4853e7","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c314a30e-8b60-4129-8a04-5bec0f30c179
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c314a30e-8b60-4129-8a04-5bec0f30c179"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fea11fee-1244-432f-b749-307db0bc5a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fea11fee-1244-432f-b749-307db0bc5a0c
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fea11fee-1244-432f-b749-307db0bc5a0c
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-33faafae-b4de-4176-816e-59a3ec745ba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33faafae-b4de-4176-816e-59a3ec745ba1
Content-Type: application/json

--- request body ---
{"handle":"qa-ac180a8d91b4","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33faafae-b4de-4176-816e-59a3ec745ba1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-33faafae-b4de-4176-816e-59a3ec745ba1"}
```
