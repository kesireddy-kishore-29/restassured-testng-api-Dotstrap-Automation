# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-05d599d4-2fd4-4428-b253-4c7b3fdef717` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-5f83ae8f-a92d-42f4-b7c5-aa05847691b7` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-aeb16421-4146-4732-b30b-b2072fcd17c6` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-9359d917-6ffa-41d4-b1a1-119474fe9e55` |
| 5 | `POST /v1/conversations` | 201 | 25 | `qa-f2a19576-52c0-42ee-97dc-5dabf008eb12` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-4ff8b89f-2afa-4b74-9174-dffbefd67dfe` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 12 | `qa-81156680-e2d5-4895-ba9b-681ba754f119` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-937437c5-8b60-46b2-b5c2-105e8491e90f` |
| 9 | `POST /v1/auth/token` | 401 | 20 | `qa-e74d5c98-84f4-4dad-808b-c29be4f450bc` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-9f3cecb0-d920-461b-9cb5-914fc2d18acb` |
| 11 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-c2c9e105-c0c3-4ef4-8ba5-d612c54a2520` |
| 12 | `POST /v1/auth/token` | 401 | 15 | `qa-43bcada2-2d71-4df4-a669-47aecf3b0362` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c1907bf7-9252-40e4-a730-0e208fdc1808` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-f3c1cb3e-14d1-4111-9439-924fd76cc833` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05d599d4-2fd4-4428-b253-4c7b3fdef717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d599d4-2fd4-4428-b253-4c7b3fdef717
Content-Type: application/json

--- request body ---
{"handle":"qa-02effa12de25","displayName":"QA 02effa12de25","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d599d4-2fd4-4428-b253-4c7b3fdef717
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
Location: /v1/accounts/qa-02effa12de25
X-Served-Region: eu
Content-Length: 181

{"id":"acc_818ee193-72d3-4244-982d-ae0e15411a93","handle":"qa-02effa12de25","displayName":"QA 02effa12de25","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.216816384Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5f83ae8f-a92d-42f4-b7c5-aa05847691b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f83ae8f-a92d-42f4-b7c5-aa05847691b7
Content-Type: application/json

--- request body ---
{"handle":"qa-0705bda121ca","displayName":"QA 0705bda121ca","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f83ae8f-a92d-42f4-b7c5-aa05847691b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-0705bda121ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6673cd4d-784f-4cc4-a45b-701da3405ff5","handle":"qa-0705bda121ca","displayName":"QA 0705bda121ca","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.275948924Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-aeb16421-4146-4732-b30b-b2072fcd17c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeb16421-4146-4732-b30b-b2072fcd17c6
Content-Type: application/json

--- request body ---
{"handle":"qa-44d1241f9b4c","displayName":"QA 44d1241f9b4c","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-aeb16421-4146-4732-b30b-b2072fcd17c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Location: /v1/accounts/qa-44d1241f9b4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69c5ad5c-4c8f-478e-ad0a-2bcbeab90de1","handle":"qa-44d1241f9b4c","displayName":"QA 44d1241f9b4c","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.348482871Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9359d917-6ffa-41d4-b1a1-119474fe9e55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9359d917-6ffa-41d4-b1a1-119474fe9e55
Content-Type: application/json

--- request body ---
{"handle":"qa-02effa12de25","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9359d917-6ffa-41d4-b1a1-119474fe9e55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_818ee193-72d3-4244-982d-ae0e15411a93"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f2a19576-52c0-42ee-97dc-5dabf008eb12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a19576-52c0-42ee-97dc-5dabf008eb12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0705bda121ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2a19576-52c0-42ee-97dc-5dabf008eb12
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
Location: /v1/conversations/cnv_afea73fd-31f3-4230-9add-c52f66bc8356
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_afea73fd-31f3-4230-9add-c52f66bc8356","subject":"Error contract","status":"open","region":"eu","participants":["qa-02effa12de25","qa-0705bda121ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.435209698Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4ff8b89f-2afa-4b74-9174-dffbefd67dfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ff8b89f-2afa-4b74-9174-dffbefd67dfe
Content-Type: application/json

--- request body ---
{"handle":"qa-44d1241f9b4c","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ff8b89f-2afa-4b74-9174-dffbefd67dfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69c5ad5c-4c8f-478e-ad0a-2bcbeab90de1"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_afea73fd-31f3-4230-9add-c52f66bc8356/close
correlation: qa-81156680-e2d5-4895-ba9b-681ba754f119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81156680-e2d5-4895-ba9b-681ba754f119
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81156680-e2d5-4895-ba9b-681ba754f119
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_afea73fd-31f3-4230-9add-c52f66bc8356/close","correlationId":"qa-81156680-e2d5-4895-ba9b-681ba754f119"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-937437c5-8b60-46b2-b5c2-105e8491e90f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-937437c5-8b60-46b2-b5c2-105e8491e90f
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-937437c5-8b60-46b2-b5c2-105e8491e90f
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
correlation: qa-e74d5c98-84f4-4dad-808b-c29be4f450bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e74d5c98-84f4-4dad-808b-c29be4f450bc
Content-Type: application/json

--- request body ---
{"handle":"qa-44d1241f9b4c","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e74d5c98-84f4-4dad-808b-c29be4f450bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e74d5c98-84f4-4dad-808b-c29be4f450bc"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9f3cecb0-d920-461b-9cb5-914fc2d18acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f3cecb0-d920-461b-9cb5-914fc2d18acb
Content-Type: application/json

--- request body ---
{"handle":"qa-0705bda121ca","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f3cecb0-d920-461b-9cb5-914fc2d18acb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6673cd4d-784f-4cc4-a45b-701da3405ff5"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2c9e105-c0c3-4ef4-8ba5-d612c54a2520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2c9e105-c0c3-4ef4-8ba5-d612c54a2520
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2c9e105-c0c3-4ef4-8ba5-d612c54a2520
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
correlation: qa-43bcada2-2d71-4df4-a669-47aecf3b0362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43bcada2-2d71-4df4-a669-47aecf3b0362
Content-Type: application/json

--- request body ---
{"handle":"qa-0705bda121ca","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43bcada2-2d71-4df4-a669-47aecf3b0362
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43bcada2-2d71-4df4-a669-47aecf3b0362"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1907bf7-9252-40e4-a730-0e208fdc1808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1907bf7-9252-40e4-a730-0e208fdc1808
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1907bf7-9252-40e4-a730-0e208fdc1808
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
correlation: qa-f3c1cb3e-14d1-4111-9439-924fd76cc833

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3c1cb3e-14d1-4111-9439-924fd76cc833
Content-Type: application/json

--- request body ---
{"handle":"qa-02effa12de25","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3c1cb3e-14d1-4111-9439-924fd76cc833
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3c1cb3e-14d1-4111-9439-924fd76cc833"}
```
