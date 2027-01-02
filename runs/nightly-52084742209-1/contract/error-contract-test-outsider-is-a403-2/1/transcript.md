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
| 1 | `POST /v1/accounts` | 201 | 377 | `qa-de0a6ebc-1ea1-4af7-aa10-c298ace262c0` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-4e4e591d-8877-485f-9666-c5cfc1c96caa` |
| 3 | `POST /v1/accounts` | 201 | 45 | `qa-72b515fd-ce00-4093-9c57-fba3be31ddc1` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-243ed761-802d-46da-89df-48dac009126c` |
| 5 | `POST /v1/conversations` | 201 | 40 | `qa-d0c5ecdb-444c-407c-a13c-438fe882eb39` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-489e2f1b-21ec-428d-be6c-cff413bd52f9` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 11 | `qa-7b51c4ab-fcfe-4856-9de0-9a4087b46a27` |
| 8 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-7c9e471e-7667-4544-ba7a-20cd02ce16e2` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-7334bd76-e91b-406f-8a33-503caa76a5ed` |
| 10 | `POST /v1/auth/token` | 200 | 22 | `qa-799bec97-81fe-45f6-ac98-dc96c2d13c87` |
| 11 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-99d10480-5c68-49a3-a358-13cccbed7744` |
| 12 | `POST /v1/auth/token` | 401 | 4 | `qa-89a0e852-1740-47ff-ac3c-6694a0caad68` |
| 13 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-9e2605e0-9959-44bc-ab89-2e27cb78b6bd` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-35316006-8609-4201-afb6-1f448f8eca57` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de0a6ebc-1ea1-4af7-aa10-c298ace262c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de0a6ebc-1ea1-4af7-aa10-c298ace262c0
Content-Type: application/json

--- request body ---
{"handle":"qa-39bfa1b93cf1","displayName":"QA 39bfa1b93cf1","password":"****","region":"eu"}

--- response: 201 in 377 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-de0a6ebc-1ea1-4af7-aa10-c298ace262c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-39bfa1b93cf1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_529b0d55-f00e-4026-8200-e8a4f15a402e","handle":"qa-39bfa1b93cf1","displayName":"QA 39bfa1b93cf1","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.065450664Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4e4e591d-8877-485f-9666-c5cfc1c96caa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e4e591d-8877-485f-9666-c5cfc1c96caa
Content-Type: application/json

--- request body ---
{"handle":"qa-0f8568457a59","displayName":"QA 0f8568457a59","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e4e591d-8877-485f-9666-c5cfc1c96caa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-0f8568457a59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_409a455f-6c41-48d7-a365-f00ababdf167","handle":"qa-0f8568457a59","displayName":"QA 0f8568457a59","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.374816569Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-72b515fd-ce00-4093-9c57-fba3be31ddc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72b515fd-ce00-4093-9c57-fba3be31ddc1
Content-Type: application/json

--- request body ---
{"handle":"qa-f86879064d4b","displayName":"QA f86879064d4b","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-72b515fd-ce00-4093-9c57-fba3be31ddc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-f86879064d4b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a65126c-e725-4d1a-9266-e1f529b4eb05","handle":"qa-f86879064d4b","displayName":"QA f86879064d4b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.416282517Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-243ed761-802d-46da-89df-48dac009126c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-243ed761-802d-46da-89df-48dac009126c
Content-Type: application/json

--- request body ---
{"handle":"qa-39bfa1b93cf1","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-243ed761-802d-46da-89df-48dac009126c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_529b0d55-f00e-4026-8200-e8a4f15a402e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d0c5ecdb-444c-407c-a13c-438fe882eb39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c5ecdb-444c-407c-a13c-438fe882eb39
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f8568457a59","subject":"Error contract","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c5ecdb-444c-407c-a13c-438fe882eb39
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
Location: /v1/conversations/cnv_9d110bad-d865-4754-a629-e1d415ae3974
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9d110bad-d865-4754-a629-e1d415ae3974","subject":"Error contract","status":"open","region":"eu","participants":["qa-39bfa1b93cf1","qa-0f8568457a59"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.527876798Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-489e2f1b-21ec-428d-be6c-cff413bd52f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-489e2f1b-21ec-428d-be6c-cff413bd52f9
Content-Type: application/json

--- request body ---
{"handle":"qa-f86879064d4b","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-489e2f1b-21ec-428d-be6c-cff413bd52f9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a65126c-e725-4d1a-9266-e1f529b4eb05"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9d110bad-d865-4754-a629-e1d415ae3974/messages
correlation: qa-7b51c4ab-fcfe-4856-9de0-9a4087b46a27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b51c4ab-fcfe-4856-9de0-9a4087b46a27
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 11 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b51c4ab-fcfe-4856-9de0-9a4087b46a27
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_9d110bad-d865-4754-a629-e1d415ae3974/messages","correlationId":"qa-7b51c4ab-fcfe-4856-9de0-9a4087b46a27"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c9e471e-7667-4544-ba7a-20cd02ce16e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c9e471e-7667-4544-ba7a-20cd02ce16e2
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c9e471e-7667-4544-ba7a-20cd02ce16e2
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
correlation: qa-7334bd76-e91b-406f-8a33-503caa76a5ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7334bd76-e91b-406f-8a33-503caa76a5ed
Content-Type: application/json

--- request body ---
{"handle":"qa-f86879064d4b","password":"****"}

--- response: 401 in 34 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7334bd76-e91b-406f-8a33-503caa76a5ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7334bd76-e91b-406f-8a33-503caa76a5ed"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-799bec97-81fe-45f6-ac98-dc96c2d13c87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-799bec97-81fe-45f6-ac98-dc96c2d13c87
Content-Type: application/json

--- request body ---
{"handle":"qa-0f8568457a59","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-799bec97-81fe-45f6-ac98-dc96c2d13c87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_409a455f-6c41-48d7-a365-f00ababdf167"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-99d10480-5c68-49a3-a358-13cccbed7744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99d10480-5c68-49a3-a358-13cccbed7744
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-99d10480-5c68-49a3-a358-13cccbed7744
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
correlation: qa-89a0e852-1740-47ff-ac3c-6694a0caad68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89a0e852-1740-47ff-ac3c-6694a0caad68
Content-Type: application/json

--- request body ---
{"handle":"qa-0f8568457a59","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89a0e852-1740-47ff-ac3c-6694a0caad68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89a0e852-1740-47ff-ac3c-6694a0caad68"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e2605e0-9959-44bc-ab89-2e27cb78b6bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2605e0-9959-44bc-ab89-2e27cb78b6bd
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e2605e0-9959-44bc-ab89-2e27cb78b6bd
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
correlation: qa-35316006-8609-4201-afb6-1f448f8eca57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35316006-8609-4201-afb6-1f448f8eca57
Content-Type: application/json

--- request body ---
{"handle":"qa-39bfa1b93cf1","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35316006-8609-4201-afb6-1f448f8eca57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35316006-8609-4201-afb6-1f448f8eca57"}
```
