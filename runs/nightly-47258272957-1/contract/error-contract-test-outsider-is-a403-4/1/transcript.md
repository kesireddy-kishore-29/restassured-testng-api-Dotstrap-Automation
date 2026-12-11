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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-d5a8b4fa-e6fb-4f89-a96d-6d9a033b1ed0` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-fe5ef8a8-7c6f-41d0-80f0-7e7b3389e548` |
| 3 | `POST /v1/accounts` | 201 | 29 | `qa-549b6d5c-323a-4389-bf3c-cea73f1daaac` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-4f158d30-ac00-4a63-920a-23adac5fe783` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-6d365404-59a1-4c5b-b116-d8960df4117f` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-a9d3a87c-976a-425e-80c0-a820135dd3eb` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 22 | `qa-7b7d3390-a93f-429a-b58f-2833fd14a864` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-2d78d1c4-2b8b-4f2c-b6bd-5aa0a9c56795` |
| 9 | `POST /v1/auth/token` | 401 | 29 | `qa-8a6e8a4f-f049-4a91-aa47-44d754d795ef` |
| 10 | `POST /v1/auth/token` | 200 | 90 | `qa-8afea130-b0bd-473d-9e7a-5185d8329aa8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6b057ed6-3c18-4e26-bf8f-ef464c0e7503` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-249e2095-4f9a-4681-a937-7ad6cf3a7a6c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-853d9f9e-9733-4007-a610-39021027d58a` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-96196296-7a1a-48b7-b9bd-32f7a1935f27` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5a8b4fa-e6fb-4f89-a96d-6d9a033b1ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a8b4fa-e6fb-4f89-a96d-6d9a033b1ed0
Content-Type: application/json

--- request body ---
{"handle":"qa-c539535d9aa6","displayName":"QA c539535d9aa6","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5a8b4fa-e6fb-4f89-a96d-6d9a033b1ed0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Location: /v1/accounts/qa-c539535d9aa6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3733dc5c-5453-421d-b60b-103bdf934ba1","handle":"qa-c539535d9aa6","displayName":"QA c539535d9aa6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.686939969Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fe5ef8a8-7c6f-41d0-80f0-7e7b3389e548

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe5ef8a8-7c6f-41d0-80f0-7e7b3389e548
Content-Type: application/json

--- request body ---
{"handle":"qa-e67e7132bea6","displayName":"QA e67e7132bea6","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe5ef8a8-7c6f-41d0-80f0-7e7b3389e548
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Location: /v1/accounts/qa-e67e7132bea6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04863190-8e25-4529-b186-a9e56362efdc","handle":"qa-e67e7132bea6","displayName":"QA e67e7132bea6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.751995331Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-549b6d5c-323a-4389-bf3c-cea73f1daaac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-549b6d5c-323a-4389-bf3c-cea73f1daaac
Content-Type: application/json

--- request body ---
{"handle":"qa-84b6d07d0820","displayName":"QA 84b6d07d0820","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-549b6d5c-323a-4389-bf3c-cea73f1daaac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Location: /v1/accounts/qa-84b6d07d0820
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffa81758-dc7a-4598-a54d-9c745ad4fbf6","handle":"qa-84b6d07d0820","displayName":"QA 84b6d07d0820","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.810890958Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4f158d30-ac00-4a63-920a-23adac5fe783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f158d30-ac00-4a63-920a-23adac5fe783
Content-Type: application/json

--- request body ---
{"handle":"qa-c539535d9aa6","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f158d30-ac00-4a63-920a-23adac5fe783
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3733dc5c-5453-421d-b60b-103bdf934ba1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6d365404-59a1-4c5b-b116-d8960df4117f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d365404-59a1-4c5b-b116-d8960df4117f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e67e7132bea6","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d365404-59a1-4c5b-b116-d8960df4117f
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
Location: /v1/conversations/cnv_d225161c-8f9c-4252-acd2-b55cfd03690c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d225161c-8f9c-4252-acd2-b55cfd03690c","subject":"Error contract","status":"open","region":"eu","participants":["qa-c539535d9aa6","qa-e67e7132bea6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.941629413Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a9d3a87c-976a-425e-80c0-a820135dd3eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9d3a87c-976a-425e-80c0-a820135dd3eb
Content-Type: application/json

--- request body ---
{"handle":"qa-84b6d07d0820","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9d3a87c-976a-425e-80c0-a820135dd3eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffa81758-dc7a-4598-a54d-9c745ad4fbf6"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d225161c-8f9c-4252-acd2-b55cfd03690c/close
correlation: qa-7b7d3390-a93f-429a-b58f-2833fd14a864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b7d3390-a93f-429a-b58f-2833fd14a864
Content-Type: application/json

--- response: 403 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b7d3390-a93f-429a-b58f-2833fd14a864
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d225161c-8f9c-4252-acd2-b55cfd03690c/close","correlationId":"qa-7b7d3390-a93f-429a-b58f-2833fd14a864"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d78d1c4-2b8b-4f2c-b6bd-5aa0a9c56795

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d78d1c4-2b8b-4f2c-b6bd-5aa0a9c56795
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d78d1c4-2b8b-4f2c-b6bd-5aa0a9c56795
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
correlation: qa-8a6e8a4f-f049-4a91-aa47-44d754d795ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a6e8a4f-f049-4a91-aa47-44d754d795ef
Content-Type: application/json

--- request body ---
{"handle":"qa-84b6d07d0820","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a6e8a4f-f049-4a91-aa47-44d754d795ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a6e8a4f-f049-4a91-aa47-44d754d795ef"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8afea130-b0bd-473d-9e7a-5185d8329aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8afea130-b0bd-473d-9e7a-5185d8329aa8
Content-Type: application/json

--- request body ---
{"handle":"qa-e67e7132bea6","password":"****"}

--- response: 200 in 90 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8afea130-b0bd-473d-9e7a-5185d8329aa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04863190-8e25-4529-b186-a9e56362efdc"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b057ed6-3c18-4e26-bf8f-ef464c0e7503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b057ed6-3c18-4e26-bf8f-ef464c0e7503
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b057ed6-3c18-4e26-bf8f-ef464c0e7503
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
correlation: qa-249e2095-4f9a-4681-a937-7ad6cf3a7a6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-249e2095-4f9a-4681-a937-7ad6cf3a7a6c
Content-Type: application/json

--- request body ---
{"handle":"qa-e67e7132bea6","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-249e2095-4f9a-4681-a937-7ad6cf3a7a6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-249e2095-4f9a-4681-a937-7ad6cf3a7a6c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-853d9f9e-9733-4007-a610-39021027d58a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-853d9f9e-9733-4007-a610-39021027d58a
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-853d9f9e-9733-4007-a610-39021027d58a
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
correlation: qa-96196296-7a1a-48b7-b9bd-32f7a1935f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96196296-7a1a-48b7-b9bd-32f7a1935f27
Content-Type: application/json

--- request body ---
{"handle":"qa-c539535d9aa6","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96196296-7a1a-48b7-b9bd-32f7a1935f27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96196296-7a1a-48b7-b9bd-32f7a1935f27"}
```
