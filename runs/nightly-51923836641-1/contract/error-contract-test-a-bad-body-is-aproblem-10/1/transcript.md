# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-076f3a3f-1734-4eb1-b47b-a042d12e9d9d` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-7e146ee3-63ca-4430-b6cc-d8280db5796d` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-930e963a-83a2-4716-9a1d-9c780c53e563` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-96f8f8fb-d5fe-4a13-a5db-9cfc524dc7fe` |
| 5 | `POST /v1/conversations` | 415 | 20 | `qa-3209f783-1dc5-4e84-8014-7bb3e19b7d38` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-aee449ba-c1f5-483e-aad1-abc53ee2830b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-7e91f789-6701-4d27-9618-2c30da54f43a` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-e2a2206a-88b3-4879-a5e8-4f1ea8c4cf50` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-3d7baed7-acf0-46f7-8745-1dca3ef27362` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-a2c8ebe2-4066-42ae-946c-99f39c077750` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-076f3a3f-1734-4eb1-b47b-a042d12e9d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076f3a3f-1734-4eb1-b47b-a042d12e9d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-a839180fffb9","displayName":"QA a839180fffb9","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-076f3a3f-1734-4eb1-b47b-a042d12e9d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Location: /v1/accounts/qa-a839180fffb9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94df91cf-71fd-40a9-8312-f69748e5909d","handle":"qa-a839180fffb9","displayName":"QA a839180fffb9","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.515906568Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7e146ee3-63ca-4430-b6cc-d8280db5796d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e146ee3-63ca-4430-b6cc-d8280db5796d
Content-Type: application/json

--- request body ---
{"handle":"qa-78864b94c428","displayName":"QA 78864b94c428","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e146ee3-63ca-4430-b6cc-d8280db5796d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-78864b94c428
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57da8861-06f0-40a7-a826-d8e059f58923","handle":"qa-78864b94c428","displayName":"QA 78864b94c428","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.558664865Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-930e963a-83a2-4716-9a1d-9c780c53e563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-930e963a-83a2-4716-9a1d-9c780c53e563
Content-Type: application/json

--- request body ---
{"handle":"qa-a839180fffb9","password":"****"}

--- response: 200 in 53 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-930e963a-83a2-4716-9a1d-9c780c53e563
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94df91cf-71fd-40a9-8312-f69748e5909d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-96f8f8fb-d5fe-4a13-a5db-9cfc524dc7fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96f8f8fb-d5fe-4a13-a5db-9cfc524dc7fe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-78864b94c428","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-96f8f8fb-d5fe-4a13-a5db-9cfc524dc7fe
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
Location: /v1/conversations/cnv_c5cf2486-7e7f-4c9b-af45-f97c188de2a5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c5cf2486-7e7f-4c9b-af45-f97c188de2a5","subject":"Error contract","status":"open","region":"eu","participants":["qa-a839180fffb9","qa-78864b94c428"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.672757908Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3209f783-1dc5-4e84-8014-7bb3e19b7d38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3209f783-1dc5-4e84-8014-7bb3e19b7d38
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3209f783-1dc5-4e84-8014-7bb3e19b7d38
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-3209f783-1dc5-4e84-8014-7bb3e19b7d38"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-aee449ba-c1f5-483e-aad1-abc53ee2830b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aee449ba-c1f5-483e-aad1-abc53ee2830b
Content-Type: application/json

--- request body ---
{"handle":"qa-78864b94c428","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-aee449ba-c1f5-483e-aad1-abc53ee2830b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57da8861-06f0-40a7-a826-d8e059f58923"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e91f789-6701-4d27-9618-2c30da54f43a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e91f789-6701-4d27-9618-2c30da54f43a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e91f789-6701-4d27-9618-2c30da54f43a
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
correlation: qa-e2a2206a-88b3-4879-a5e8-4f1ea8c4cf50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2a2206a-88b3-4879-a5e8-4f1ea8c4cf50
Content-Type: application/json

--- request body ---
{"handle":"qa-78864b94c428","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2a2206a-88b3-4879-a5e8-4f1ea8c4cf50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2a2206a-88b3-4879-a5e8-4f1ea8c4cf50"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d7baed7-acf0-46f7-8745-1dca3ef27362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d7baed7-acf0-46f7-8745-1dca3ef27362
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d7baed7-acf0-46f7-8745-1dca3ef27362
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
correlation: qa-a2c8ebe2-4066-42ae-946c-99f39c077750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2c8ebe2-4066-42ae-946c-99f39c077750
Content-Type: application/json

--- request body ---
{"handle":"qa-a839180fffb9","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2c8ebe2-4066-42ae-946c-99f39c077750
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2c8ebe2-4066-42ae-946c-99f39c077750"}
```
