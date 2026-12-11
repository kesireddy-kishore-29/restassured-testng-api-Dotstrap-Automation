# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-986f24b5-83f8-4c0c-a704-8052159d88f6` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-30c4d8a0-1abb-44ee-8384-923841d82328` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-8b58a976-56f7-4dc4-bc94-66a5ebd426df` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-c0ea1ace-14b5-45f4-a889-f2a6e6a317e4` |
| 5 | `POST /v1/conversations` | 400 | 22 | `qa-5b96887d-5a20-43f2-9113-fba42c504ef9` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-c0c6c3a2-495f-40cb-8d4a-4380214c78bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ac6f8dab-d053-448b-ad46-dad9f4bd0465` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-798c9bfd-86c1-4023-9da1-7d60a94a7361` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-bf107132-0cce-4084-b199-937b45299629` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-226e2833-c221-466d-bd70-47585c62bf2b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-986f24b5-83f8-4c0c-a704-8052159d88f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-986f24b5-83f8-4c0c-a704-8052159d88f6
Content-Type: application/json

--- request body ---
{"handle":"qa-5dfb53216ee2","displayName":"QA 5dfb53216ee2","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-986f24b5-83f8-4c0c-a704-8052159d88f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-5dfb53216ee2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5daec51e-e77b-4254-bac0-9c8e6fb93b73","handle":"qa-5dfb53216ee2","displayName":"QA 5dfb53216ee2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.189404198Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-30c4d8a0-1abb-44ee-8384-923841d82328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30c4d8a0-1abb-44ee-8384-923841d82328
Content-Type: application/json

--- request body ---
{"handle":"qa-478942ecbe7c","displayName":"QA 478942ecbe7c","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-30c4d8a0-1abb-44ee-8384-923841d82328
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Location: /v1/accounts/qa-478942ecbe7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e583db25-f949-44ef-a354-20cc48eb4bb9","handle":"qa-478942ecbe7c","displayName":"QA 478942ecbe7c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.231355511Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8b58a976-56f7-4dc4-bc94-66a5ebd426df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b58a976-56f7-4dc4-bc94-66a5ebd426df
Content-Type: application/json

--- request body ---
{"handle":"qa-5dfb53216ee2","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b58a976-56f7-4dc4-bc94-66a5ebd426df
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5daec51e-e77b-4254-bac0-9c8e6fb93b73"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c0ea1ace-14b5-45f4-a889-f2a6e6a317e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0ea1ace-14b5-45f4-a889-f2a6e6a317e4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-478942ecbe7c","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0ea1ace-14b5-45f4-a889-f2a6e6a317e4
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
Location: /v1/conversations/cnv_90036c65-9686-4e91-8ae4-42e236c04a23
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_90036c65-9686-4e91-8ae4-42e236c04a23","subject":"Error contract","status":"open","region":"eu","participants":["qa-5dfb53216ee2","qa-478942ecbe7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.319857528Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5b96887d-5a20-43f2-9113-fba42c504ef9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b96887d-5a20-43f2-9113-fba42c504ef9
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b96887d-5a20-43f2-9113-fba42c504ef9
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-5b96887d-5a20-43f2-9113-fba42c504ef9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c0c6c3a2-495f-40cb-8d4a-4380214c78bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0c6c3a2-495f-40cb-8d4a-4380214c78bc
Content-Type: application/json

--- request body ---
{"handle":"qa-478942ecbe7c","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0c6c3a2-495f-40cb-8d4a-4380214c78bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e583db25-f949-44ef-a354-20cc48eb4bb9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac6f8dab-d053-448b-ad46-dad9f4bd0465

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac6f8dab-d053-448b-ad46-dad9f4bd0465
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac6f8dab-d053-448b-ad46-dad9f4bd0465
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
correlation: qa-798c9bfd-86c1-4023-9da1-7d60a94a7361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798c9bfd-86c1-4023-9da1-7d60a94a7361
Content-Type: application/json

--- request body ---
{"handle":"qa-478942ecbe7c","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-798c9bfd-86c1-4023-9da1-7d60a94a7361
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-798c9bfd-86c1-4023-9da1-7d60a94a7361"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf107132-0cce-4084-b199-937b45299629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf107132-0cce-4084-b199-937b45299629
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf107132-0cce-4084-b199-937b45299629
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-226e2833-c221-466d-bd70-47585c62bf2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-226e2833-c221-466d-bd70-47585c62bf2b
Content-Type: application/json

--- request body ---
{"handle":"qa-5dfb53216ee2","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-226e2833-c221-466d-bd70-47585c62bf2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-226e2833-c221-466d-bd70-47585c62bf2b"}
```
