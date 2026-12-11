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
| 1 | `POST /v1/accounts` | 201 | 67 | `qa-d9a22784-f4d4-4d6e-a7a3-56a2abbc6531` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-85091174-73b9-45d9-9c96-3be11bc6a646` |
| 3 | `POST /v1/accounts` | 201 | 50 | `qa-1a239536-c65b-4b32-bf73-0a3a2d7842bc` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-cb0ccc7e-0754-4a3f-9878-afb109ceab1f` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-1c62b559-3f2b-4782-be56-479ab53b0ea3` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-91045a0b-c844-44f5-9e87-1d01fe0197bc` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 20 | `qa-91ce2812-27ab-4c9d-8890-6e09c401cbfe` |
| 8 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-779d578b-bca8-4a2a-8963-1defba603554` |
| 9 | `POST /v1/auth/token` | 401 | 23 | `qa-b031ca46-0fb1-4d36-8866-9467b74c46b1` |
| 10 | `POST /v1/auth/token` | 200 | 24 | `qa-ce762f79-ae51-45fb-be2f-331295a66df0` |
| 11 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-b5171231-3ba2-4ff5-8a75-dfade497a79f` |
| 12 | `POST /v1/auth/token` | 401 | 27 | `qa-f95bb7d6-a86f-4df9-9ca4-dcaf7a926981` |
| 13 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-a2c7c6b5-25ce-49b1-9c10-0309c98be1ae` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-3626ea9d-a8d3-40e6-8a17-44cc9e596ae6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d9a22784-f4d4-4d6e-a7a3-56a2abbc6531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9a22784-f4d4-4d6e-a7a3-56a2abbc6531
Content-Type: application/json

--- request body ---
{"handle":"qa-6838609e46ca","displayName":"QA 6838609e46ca","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9a22784-f4d4-4d6e-a7a3-56a2abbc6531
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-6838609e46ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0228b35d-80d9-4bf3-88a1-17f414c548cf","handle":"qa-6838609e46ca","displayName":"QA 6838609e46ca","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.802199518Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-85091174-73b9-45d9-9c96-3be11bc6a646

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85091174-73b9-45d9-9c96-3be11bc6a646
Content-Type: application/json

--- request body ---
{"handle":"qa-92f0db5808df","displayName":"QA 92f0db5808df","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-85091174-73b9-45d9-9c96-3be11bc6a646
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-92f0db5808df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4284e648-4853-40c9-a885-ef0ddb197f7e","handle":"qa-92f0db5808df","displayName":"QA 92f0db5808df","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.849940823Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-1a239536-c65b-4b32-bf73-0a3a2d7842bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a239536-c65b-4b32-bf73-0a3a2d7842bc
Content-Type: application/json

--- request body ---
{"handle":"qa-d408086b2cc4","displayName":"QA d408086b2cc4","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a239536-c65b-4b32-bf73-0a3a2d7842bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-d408086b2cc4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_90c401f6-eac1-437f-b7c9-e042339da116","handle":"qa-d408086b2cc4","displayName":"QA d408086b2cc4","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.940319802Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-cb0ccc7e-0754-4a3f-9878-afb109ceab1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb0ccc7e-0754-4a3f-9878-afb109ceab1f
Content-Type: application/json

--- request body ---
{"handle":"qa-6838609e46ca","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb0ccc7e-0754-4a3f-9878-afb109ceab1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0228b35d-80d9-4bf3-88a1-17f414c548cf"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1c62b559-3f2b-4782-be56-479ab53b0ea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c62b559-3f2b-4782-be56-479ab53b0ea3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-92f0db5808df","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c62b559-3f2b-4782-be56-479ab53b0ea3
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
Location: /v1/conversations/cnv_cc814b86-6690-4afd-998e-046f3425dc67
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cc814b86-6690-4afd-998e-046f3425dc67","subject":"Error contract","status":"open","region":"eu","participants":["qa-6838609e46ca","qa-92f0db5808df"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:18.032006559Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-91045a0b-c844-44f5-9e87-1d01fe0197bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91045a0b-c844-44f5-9e87-1d01fe0197bc
Content-Type: application/json

--- request body ---
{"handle":"qa-d408086b2cc4","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-91045a0b-c844-44f5-9e87-1d01fe0197bc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_90c401f6-eac1-437f-b7c9-e042339da116"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_cc814b86-6690-4afd-998e-046f3425dc67/messages
correlation: qa-91ce2812-27ab-4c9d-8890-6e09c401cbfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91ce2812-27ab-4c9d-8890-6e09c401cbfe
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91ce2812-27ab-4c9d-8890-6e09c401cbfe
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_cc814b86-6690-4afd-998e-046f3425dc67/messages","correlationId":"qa-91ce2812-27ab-4c9d-8890-6e09c401cbfe"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-779d578b-bca8-4a2a-8963-1defba603554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-779d578b-bca8-4a2a-8963-1defba603554
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-779d578b-bca8-4a2a-8963-1defba603554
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
correlation: qa-b031ca46-0fb1-4d36-8866-9467b74c46b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b031ca46-0fb1-4d36-8866-9467b74c46b1
Content-Type: application/json

--- request body ---
{"handle":"qa-d408086b2cc4","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b031ca46-0fb1-4d36-8866-9467b74c46b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b031ca46-0fb1-4d36-8866-9467b74c46b1"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ce762f79-ae51-45fb-be2f-331295a66df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce762f79-ae51-45fb-be2f-331295a66df0
Content-Type: application/json

--- request body ---
{"handle":"qa-92f0db5808df","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce762f79-ae51-45fb-be2f-331295a66df0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4284e648-4853-40c9-a885-ef0ddb197f7e"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5171231-3ba2-4ff5-8a75-dfade497a79f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5171231-3ba2-4ff5-8a75-dfade497a79f
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5171231-3ba2-4ff5-8a75-dfade497a79f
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
correlation: qa-f95bb7d6-a86f-4df9-9ca4-dcaf7a926981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f95bb7d6-a86f-4df9-9ca4-dcaf7a926981
Content-Type: application/json

--- request body ---
{"handle":"qa-92f0db5808df","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f95bb7d6-a86f-4df9-9ca4-dcaf7a926981
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f95bb7d6-a86f-4df9-9ca4-dcaf7a926981"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2c7c6b5-25ce-49b1-9c10-0309c98be1ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2c7c6b5-25ce-49b1-9c10-0309c98be1ae
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2c7c6b5-25ce-49b1-9c10-0309c98be1ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3626ea9d-a8d3-40e6-8a17-44cc9e596ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3626ea9d-a8d3-40e6-8a17-44cc9e596ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-6838609e46ca","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3626ea9d-a8d3-40e6-8a17-44cc9e596ae6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3626ea9d-a8d3-40e6-8a17-44cc9e596ae6"}
```
