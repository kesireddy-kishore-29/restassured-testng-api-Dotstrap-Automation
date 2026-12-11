# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-207a0ba6-7a8d-4e84-a474-0b04f304be22` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-a639fa94-e192-412e-acfa-b592eb964d97` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-a4265f65-e602-42cb-90bc-9aa7ea6c8370` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-3e527644-9ae9-46af-b825-dcabf7ea059a` |
| 5 | `POST /v1/accounts` | 422 | 28 | `qa-37a415a3-8996-41c4-a196-d0f29b7a7ac3` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-7509dd94-6ffa-44f8-ae2e-699a07016207` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-877ef0d0-d983-4382-99a5-60a6d2733985` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-3b3e9b11-4172-47ae-8c1f-2dfd8288aa49` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-68cbb602-18a6-4a07-85a6-bdb670c7866a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-38280403-33eb-4a37-beba-e2bbe8520dd9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-207a0ba6-7a8d-4e84-a474-0b04f304be22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-207a0ba6-7a8d-4e84-a474-0b04f304be22
Content-Type: application/json

--- request body ---
{"handle":"qa-106f5c75cfd1","displayName":"QA 106f5c75cfd1","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-207a0ba6-7a8d-4e84-a474-0b04f304be22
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
Location: /v1/accounts/qa-106f5c75cfd1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7a3b23e-2958-41ec-bd65-251e3019761b","handle":"qa-106f5c75cfd1","displayName":"QA 106f5c75cfd1","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.479139836Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a639fa94-e192-412e-acfa-b592eb964d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a639fa94-e192-412e-acfa-b592eb964d97
Content-Type: application/json

--- request body ---
{"handle":"qa-63488639cd43","displayName":"QA 63488639cd43","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a639fa94-e192-412e-acfa-b592eb964d97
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
Location: /v1/accounts/qa-63488639cd43
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fd4094e-44df-452c-ae29-48d972abf5b9","handle":"qa-63488639cd43","displayName":"QA 63488639cd43","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.536686939Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4265f65-e602-42cb-90bc-9aa7ea6c8370

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4265f65-e602-42cb-90bc-9aa7ea6c8370
Content-Type: application/json

--- request body ---
{"handle":"qa-106f5c75cfd1","password":"****"}

--- response: 200 in 58 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4265f65-e602-42cb-90bc-9aa7ea6c8370
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7a3b23e-2958-41ec-bd65-251e3019761b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3e527644-9ae9-46af-b825-dcabf7ea059a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e527644-9ae9-46af-b825-dcabf7ea059a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-63488639cd43","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e527644-9ae9-46af-b825-dcabf7ea059a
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
Location: /v1/conversations/cnv_b98cf24c-5152-47b4-a548-1796d357fbad
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b98cf24c-5152-47b4-a548-1796d357fbad","subject":"Error contract","status":"open","region":"eu","participants":["qa-106f5c75cfd1","qa-63488639cd43"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.655913253Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-37a415a3-8996-41c4-a196-d0f29b7a7ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37a415a3-8996-41c4-a196-d0f29b7a7ac3
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37a415a3-8996-41c4-a196-d0f29b7a7ac3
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
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-37a415a3-8996-41c4-a196-d0f29b7a7ac3","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7509dd94-6ffa-44f8-ae2e-699a07016207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7509dd94-6ffa-44f8-ae2e-699a07016207
Content-Type: application/json

--- request body ---
{"handle":"qa-63488639cd43","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7509dd94-6ffa-44f8-ae2e-699a07016207
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fd4094e-44df-452c-ae29-48d972abf5b9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-877ef0d0-d983-4382-99a5-60a6d2733985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-877ef0d0-d983-4382-99a5-60a6d2733985
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-877ef0d0-d983-4382-99a5-60a6d2733985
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
correlation: qa-3b3e9b11-4172-47ae-8c1f-2dfd8288aa49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b3e9b11-4172-47ae-8c1f-2dfd8288aa49
Content-Type: application/json

--- request body ---
{"handle":"qa-63488639cd43","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b3e9b11-4172-47ae-8c1f-2dfd8288aa49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b3e9b11-4172-47ae-8c1f-2dfd8288aa49"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68cbb602-18a6-4a07-85a6-bdb670c7866a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cbb602-18a6-4a07-85a6-bdb670c7866a
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68cbb602-18a6-4a07-85a6-bdb670c7866a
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
correlation: qa-38280403-33eb-4a37-beba-e2bbe8520dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38280403-33eb-4a37-beba-e2bbe8520dd9
Content-Type: application/json

--- request body ---
{"handle":"qa-106f5c75cfd1","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38280403-33eb-4a37-beba-e2bbe8520dd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38280403-33eb-4a37-beba-e2bbe8520dd9"}
```
