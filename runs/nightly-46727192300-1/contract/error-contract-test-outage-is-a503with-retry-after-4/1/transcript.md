# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-1809174c-133b-4476-95a1-9ab9f2d97b16` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-afa41af5-ec65-4d97-96f6-ed29e6f13124` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-7feb8e0a-ae6f-4900-957e-ba63810d23e0` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-aaea24ba-49bf-4d6e-a1c1-0344287bc9b4` |
| 5 | `DELETE /v1/accounts/me` | 503 | 22 | `qa-96bf4789-4580-4c91-802c-e068f4f932bc` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-7534b620-af0a-4464-b475-c7c5adca1566` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-69828fbc-0fd6-438d-ad3b-85ff370f5275` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-a8f1ac2c-e88c-46f6-97a9-ac817f586275` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2c504771-238d-4bb9-ab66-8734fbf99d0f` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-2412fe26-198a-4c36-b1c0-ba6ba7592f94` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1809174c-133b-4476-95a1-9ab9f2d97b16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1809174c-133b-4476-95a1-9ab9f2d97b16
Content-Type: application/json

--- request body ---
{"handle":"qa-3439253680e1","displayName":"QA 3439253680e1","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-1809174c-133b-4476-95a1-9ab9f2d97b16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 7
Location: /v1/accounts/qa-3439253680e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05b9a74a-1c8b-43b4-a56a-5e52f6c0c3e6","handle":"qa-3439253680e1","displayName":"QA 3439253680e1","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.770296884Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-afa41af5-ec65-4d97-96f6-ed29e6f13124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afa41af5-ec65-4d97-96f6-ed29e6f13124
Content-Type: application/json

--- request body ---
{"handle":"qa-db0654ba46bc","displayName":"QA db0654ba46bc","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-afa41af5-ec65-4d97-96f6-ed29e6f13124
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 7
Location: /v1/accounts/qa-db0654ba46bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6ea81294-3afc-417d-ad55-cd607f00a67c","handle":"qa-db0654ba46bc","displayName":"QA db0654ba46bc","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.828443427Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7feb8e0a-ae6f-4900-957e-ba63810d23e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7feb8e0a-ae6f-4900-957e-ba63810d23e0
Content-Type: application/json

--- request body ---
{"handle":"qa-3439253680e1","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7feb8e0a-ae6f-4900-957e-ba63810d23e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05b9a74a-1c8b-43b4-a56a-5e52f6c0c3e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aaea24ba-49bf-4d6e-a1c1-0344287bc9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaea24ba-49bf-4d6e-a1c1-0344287bc9b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-db0654ba46bc","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaea24ba-49bf-4d6e-a1c1-0344287bc9b4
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
Location: /v1/conversations/cnv_2bfd5a2a-5db8-481d-8bcc-393fe456eee6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2bfd5a2a-5db8-481d-8bcc-393fe456eee6","subject":"Error contract","status":"open","region":"eu","participants":["qa-3439253680e1","qa-db0654ba46bc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:41.932933576Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96bf4789-4580-4c91-802c-e068f4f932bc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3c5c8768-5977-436b-84a3-0de875603809
X-Correlation-Id: qa-96bf4789-4580-4c91-802c-e068f4f932bc
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96bf4789-4580-4c91-802c-e068f4f932bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-96bf4789-4580-4c91-802c-e068f4f932bc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7534b620-af0a-4464-b475-c7c5adca1566

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7534b620-af0a-4464-b475-c7c5adca1566
Content-Type: application/json

--- request body ---
{"handle":"qa-db0654ba46bc","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7534b620-af0a-4464-b475-c7c5adca1566
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6ea81294-3afc-417d-ad55-cd607f00a67c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69828fbc-0fd6-438d-ad3b-85ff370f5275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69828fbc-0fd6-438d-ad3b-85ff370f5275
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69828fbc-0fd6-438d-ad3b-85ff370f5275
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
correlation: qa-a8f1ac2c-e88c-46f6-97a9-ac817f586275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8f1ac2c-e88c-46f6-97a9-ac817f586275
Content-Type: application/json

--- request body ---
{"handle":"qa-db0654ba46bc","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8f1ac2c-e88c-46f6-97a9-ac817f586275
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8f1ac2c-e88c-46f6-97a9-ac817f586275"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c504771-238d-4bb9-ab66-8734fbf99d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c504771-238d-4bb9-ab66-8734fbf99d0f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c504771-238d-4bb9-ab66-8734fbf99d0f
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
correlation: qa-2412fe26-198a-4c36-b1c0-ba6ba7592f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2412fe26-198a-4c36-b1c0-ba6ba7592f94
Content-Type: application/json

--- request body ---
{"handle":"qa-3439253680e1","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2412fe26-198a-4c36-b1c0-ba6ba7592f94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2412fe26-198a-4c36-b1c0-ba6ba7592f94"}
```
