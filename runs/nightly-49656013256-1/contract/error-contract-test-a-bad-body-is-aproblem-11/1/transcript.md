# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-155cb5bb-b456-4724-b3d1-1848808fb418` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-b66abbe1-478a-4c38-ba1f-68480197efa6` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-2895b4c4-c068-4462-b07b-3d19b0b82a5e` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-d5a066df-d3fa-4ed5-827f-fced5555a617` |
| 5 | `POST /v1/conversations` | 422 | 14 | `qa-e05dcc3c-094d-403b-a453-91637bad8ae1` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-5233e9ec-f4db-45c9-93b6-1aeb06bc6dec` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-dcf23a95-9f9b-42d0-82ca-8cb1db8bfe9b` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-82a7b319-24d3-4e73-8464-2686c1b377a9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-b3cf7882-25cc-4ac0-b51e-74a13a5d5bfc` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-425aeca9-fe1c-446f-b8b8-885ffe1d9cd6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-155cb5bb-b456-4724-b3d1-1848808fb418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-155cb5bb-b456-4724-b3d1-1848808fb418
Content-Type: application/json

--- request body ---
{"handle":"qa-7d75b18d324c","displayName":"QA 7d75b18d324c","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-155cb5bb-b456-4724-b3d1-1848808fb418
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Location: /v1/accounts/qa-7d75b18d324c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d728740-4f25-466e-bdc6-466e6e60e110","handle":"qa-7d75b18d324c","displayName":"QA 7d75b18d324c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.179550576Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b66abbe1-478a-4c38-ba1f-68480197efa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66abbe1-478a-4c38-ba1f-68480197efa6
Content-Type: application/json

--- request body ---
{"handle":"qa-7156f30de38c","displayName":"QA 7156f30de38c","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66abbe1-478a-4c38-ba1f-68480197efa6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Location: /v1/accounts/qa-7156f30de38c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9985579-834f-403a-a114-e45d982e7904","handle":"qa-7156f30de38c","displayName":"QA 7156f30de38c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.209855126Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2895b4c4-c068-4462-b07b-3d19b0b82a5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2895b4c4-c068-4462-b07b-3d19b0b82a5e
Content-Type: application/json

--- request body ---
{"handle":"qa-7d75b18d324c","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2895b4c4-c068-4462-b07b-3d19b0b82a5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d728740-4f25-466e-bdc6-466e6e60e110"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d5a066df-d3fa-4ed5-827f-fced5555a617

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a066df-d3fa-4ed5-827f-fced5555a617
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7156f30de38c","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5a066df-d3fa-4ed5-827f-fced5555a617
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
Location: /v1/conversations/cnv_57bbd0f0-0e8d-40dc-9040-25a1b29f5d81
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_57bbd0f0-0e8d-40dc-9040-25a1b29f5d81","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d75b18d324c","qa-7156f30de38c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.298320288Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e05dcc3c-094d-403b-a453-91637bad8ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e05dcc3c-094d-403b-a453-91637bad8ae1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7156f30de38c","subject":" ","message":"Hi"}

--- response: 422 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e05dcc3c-094d-403b-a453-91637bad8ae1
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-e05dcc3c-094d-403b-a453-91637bad8ae1","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5233e9ec-f4db-45c9-93b6-1aeb06bc6dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5233e9ec-f4db-45c9-93b6-1aeb06bc6dec
Content-Type: application/json

--- request body ---
{"handle":"qa-7156f30de38c","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-5233e9ec-f4db-45c9-93b6-1aeb06bc6dec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9985579-834f-403a-a114-e45d982e7904"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dcf23a95-9f9b-42d0-82ca-8cb1db8bfe9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf23a95-9f9b-42d0-82ca-8cb1db8bfe9b
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dcf23a95-9f9b-42d0-82ca-8cb1db8bfe9b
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
correlation: qa-82a7b319-24d3-4e73-8464-2686c1b377a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a7b319-24d3-4e73-8464-2686c1b377a9
Content-Type: application/json

--- request body ---
{"handle":"qa-7156f30de38c","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82a7b319-24d3-4e73-8464-2686c1b377a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82a7b319-24d3-4e73-8464-2686c1b377a9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3cf7882-25cc-4ac0-b51e-74a13a5d5bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3cf7882-25cc-4ac0-b51e-74a13a5d5bfc
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3cf7882-25cc-4ac0-b51e-74a13a5d5bfc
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
correlation: qa-425aeca9-fe1c-446f-b8b8-885ffe1d9cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-425aeca9-fe1c-446f-b8b8-885ffe1d9cd6
Content-Type: application/json

--- request body ---
{"handle":"qa-7d75b18d324c","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-425aeca9-fe1c-446f-b8b8-885ffe1d9cd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-425aeca9-fe1c-446f-b8b8-885ffe1d9cd6"}
```
