# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-1edaddf2-ebca-49db-b4a4-f41137993e26` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-a71fd688-b0ad-44d2-bf80-4d7727e4df91` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-4239c37d-a3e3-4c3b-afb5-7bdd08b7d6dc` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-2e7d2084-62e1-4321-87a9-78e4fcdf16bf` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 33 | `qa-7e4405ff-95ed-4197-8462-5671b04154f0` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-5f5bc5af-8630-4fcd-bd55-5c8649c13f9c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 57 | `qa-40c1590a-905a-4fd1-8946-252121dca1b3` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-3211a0dd-040c-47fc-b343-16a39b2111bc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ec9bf52e-5042-44ae-8c04-a0c6c702da7c` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-9996e94a-98de-4d7d-9434-e5ad236d5805` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1edaddf2-ebca-49db-b4a4-f41137993e26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1edaddf2-ebca-49db-b4a4-f41137993e26
Content-Type: application/json

--- request body ---
{"handle":"qa-b99ff85c731f","displayName":"QA b99ff85c731f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1edaddf2-ebca-49db-b4a4-f41137993e26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Location: /v1/accounts/qa-b99ff85c731f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93445240-acb1-4c86-ac7a-3d407b5bbace","handle":"qa-b99ff85c731f","displayName":"QA b99ff85c731f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.187702957Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a71fd688-b0ad-44d2-bf80-4d7727e4df91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a71fd688-b0ad-44d2-bf80-4d7727e4df91
Content-Type: application/json

--- request body ---
{"handle":"qa-9df2b188396e","displayName":"QA 9df2b188396e","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a71fd688-b0ad-44d2-bf80-4d7727e4df91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Location: /v1/accounts/qa-9df2b188396e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d21c8609-70cc-41ae-9739-33845abf9b91","handle":"qa-9df2b188396e","displayName":"QA 9df2b188396e","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.241631556Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4239c37d-a3e3-4c3b-afb5-7bdd08b7d6dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4239c37d-a3e3-4c3b-afb5-7bdd08b7d6dc
Content-Type: application/json

--- request body ---
{"handle":"qa-b99ff85c731f","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4239c37d-a3e3-4c3b-afb5-7bdd08b7d6dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93445240-acb1-4c86-ac7a-3d407b5bbace"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2e7d2084-62e1-4321-87a9-78e4fcdf16bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e7d2084-62e1-4321-87a9-78e4fcdf16bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9df2b188396e","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e7d2084-62e1-4321-87a9-78e4fcdf16bf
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
Location: /v1/conversations/cnv_1aea021d-884f-4453-8ee2-ceb1712d7f3f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1aea021d-884f-4453-8ee2-ceb1712d7f3f","subject":"Error contract","status":"open","region":"eu","participants":["qa-b99ff85c731f","qa-9df2b188396e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.323726137Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_1aea021d-884f-4453-8ee2-ceb1712d7f3f/messages
correlation: qa-7e4405ff-95ed-4197-8462-5671b04154f0

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e87bc2a7-d92a-4a08-a144-2ba968cdbda1
X-Correlation-Id: qa-7e4405ff-95ed-4197-8462-5671b04154f0
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e4405ff-95ed-4197-8462-5671b04154f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1aea021d-884f-4453-8ee2-ceb1712d7f3f/messages","correlationId":"qa-7e4405ff-95ed-4197-8462-5671b04154f0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5f5bc5af-8630-4fcd-bd55-5c8649c13f9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f5bc5af-8630-4fcd-bd55-5c8649c13f9c
Content-Type: application/json

--- request body ---
{"handle":"qa-9df2b188396e","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f5bc5af-8630-4fcd-bd55-5c8649c13f9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d21c8609-70cc-41ae-9739-33845abf9b91"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40c1590a-905a-4fd1-8946-252121dca1b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40c1590a-905a-4fd1-8946-252121dca1b3
Content-Type: application/json

--- response: 204 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40c1590a-905a-4fd1-8946-252121dca1b3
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
correlation: qa-3211a0dd-040c-47fc-b343-16a39b2111bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3211a0dd-040c-47fc-b343-16a39b2111bc
Content-Type: application/json

--- request body ---
{"handle":"qa-9df2b188396e","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3211a0dd-040c-47fc-b343-16a39b2111bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3211a0dd-040c-47fc-b343-16a39b2111bc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec9bf52e-5042-44ae-8c04-a0c6c702da7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec9bf52e-5042-44ae-8c04-a0c6c702da7c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec9bf52e-5042-44ae-8c04-a0c6c702da7c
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
correlation: qa-9996e94a-98de-4d7d-9434-e5ad236d5805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9996e94a-98de-4d7d-9434-e5ad236d5805
Content-Type: application/json

--- request body ---
{"handle":"qa-b99ff85c731f","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9996e94a-98de-4d7d-9434-e5ad236d5805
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9996e94a-98de-4d7d-9434-e5ad236d5805"}
```
