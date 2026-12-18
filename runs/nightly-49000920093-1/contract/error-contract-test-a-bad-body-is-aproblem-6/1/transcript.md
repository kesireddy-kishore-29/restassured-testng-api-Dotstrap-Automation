# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-861b7d35-189f-4d3e-9454-5c390a3c32cc` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-6baee68d-1886-4e64-a827-8d562497fdd3` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-9f26213e-dae9-4ac7-8f57-c87f94035383` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-6825d62a-e219-411d-9386-75dd11a22649` |
| 5 | `PATCH /v1/accounts/me` | 400 | 16 | `qa-eef84c87-0d1b-4f10-8a30-0a65e4ecca7e` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-4d66b4bf-50b8-4766-9260-ad083e5f8d80` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-1192a156-79f1-4d15-9486-86f6f65ad655` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-edae8ced-974d-4cbb-8b31-bc3dd9f7f140` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-d2c2ebf3-da21-43ff-bc69-330f9f3fe767` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-56d2e856-4f61-4750-96e0-c50411daeea0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-861b7d35-189f-4d3e-9454-5c390a3c32cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861b7d35-189f-4d3e-9454-5c390a3c32cc
Content-Type: application/json

--- request body ---
{"handle":"qa-93561183cfae","displayName":"QA 93561183cfae","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-861b7d35-189f-4d3e-9454-5c390a3c32cc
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
Location: /v1/accounts/qa-93561183cfae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01880763-aca9-43fb-a5bc-67666199efbd","handle":"qa-93561183cfae","displayName":"QA 93561183cfae","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.891480015Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6baee68d-1886-4e64-a827-8d562497fdd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6baee68d-1886-4e64-a827-8d562497fdd3
Content-Type: application/json

--- request body ---
{"handle":"qa-53a1736f310d","displayName":"QA 53a1736f310d","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6baee68d-1886-4e64-a827-8d562497fdd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Location: /v1/accounts/qa-53a1736f310d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5968cd05-fc97-4dc9-9940-6a331924b267","handle":"qa-53a1736f310d","displayName":"QA 53a1736f310d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.943909084Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9f26213e-dae9-4ac7-8f57-c87f94035383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f26213e-dae9-4ac7-8f57-c87f94035383
Content-Type: application/json

--- request body ---
{"handle":"qa-93561183cfae","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f26213e-dae9-4ac7-8f57-c87f94035383
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01880763-aca9-43fb-a5bc-67666199efbd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6825d62a-e219-411d-9386-75dd11a22649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6825d62a-e219-411d-9386-75dd11a22649
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-53a1736f310d","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6825d62a-e219-411d-9386-75dd11a22649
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
Location: /v1/conversations/cnv_bd095927-96c7-4c34-8bfc-cf42f6189e6c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd095927-96c7-4c34-8bfc-cf42f6189e6c","subject":"Error contract","status":"open","region":"eu","participants":["qa-93561183cfae","qa-53a1736f310d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.020862756Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-eef84c87-0d1b-4f10-8a30-0a65e4ecca7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef84c87-0d1b-4f10-8a30-0a65e4ecca7e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eef84c87-0d1b-4f10-8a30-0a65e4ecca7e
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-eef84c87-0d1b-4f10-8a30-0a65e4ecca7e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4d66b4bf-50b8-4766-9260-ad083e5f8d80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d66b4bf-50b8-4766-9260-ad083e5f8d80
Content-Type: application/json

--- request body ---
{"handle":"qa-53a1736f310d","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d66b4bf-50b8-4766-9260-ad083e5f8d80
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5968cd05-fc97-4dc9-9940-6a331924b267"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1192a156-79f1-4d15-9486-86f6f65ad655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1192a156-79f1-4d15-9486-86f6f65ad655
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1192a156-79f1-4d15-9486-86f6f65ad655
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
correlation: qa-edae8ced-974d-4cbb-8b31-bc3dd9f7f140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edae8ced-974d-4cbb-8b31-bc3dd9f7f140
Content-Type: application/json

--- request body ---
{"handle":"qa-53a1736f310d","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edae8ced-974d-4cbb-8b31-bc3dd9f7f140
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-edae8ced-974d-4cbb-8b31-bc3dd9f7f140"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2c2ebf3-da21-43ff-bc69-330f9f3fe767

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2c2ebf3-da21-43ff-bc69-330f9f3fe767
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2c2ebf3-da21-43ff-bc69-330f9f3fe767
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
correlation: qa-56d2e856-4f61-4750-96e0-c50411daeea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56d2e856-4f61-4750-96e0-c50411daeea0
Content-Type: application/json

--- request body ---
{"handle":"qa-93561183cfae","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56d2e856-4f61-4750-96e0-c50411daeea0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56d2e856-4f61-4750-96e0-c50411daeea0"}
```
