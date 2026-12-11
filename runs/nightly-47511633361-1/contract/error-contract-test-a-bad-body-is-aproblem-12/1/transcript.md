# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-9e673f69-618a-497e-b243-50ff540ed174` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-91976809-5be4-4155-8585-f527183e684b` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-d9153abe-e629-4f2d-a7b5-81a40ba78f3b` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-a6d4f2fe-0e69-4773-ab6d-17287c3edd4c` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 24 | `qa-a1c0b843-ed0a-4a25-8c28-341fd55ac1b4` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-d6bb8e97-238f-4403-ad37-c2203a4592bb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-63478346-0722-4c2d-a5a7-ba12f924c025` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-8098ea6e-8bb7-4b18-9741-42dde6f589c6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-caea1098-8477-4791-b129-5b441689cff2` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-81ffa46d-9174-46a1-8068-7143129c870d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e673f69-618a-497e-b243-50ff540ed174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e673f69-618a-497e-b243-50ff540ed174
Content-Type: application/json

--- request body ---
{"handle":"qa-13c7b48f30bf","displayName":"QA 13c7b48f30bf","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e673f69-618a-497e-b243-50ff540ed174
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Location: /v1/accounts/qa-13c7b48f30bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a39d50a-02c6-4f4e-a943-29717d5f9e09","handle":"qa-13c7b48f30bf","displayName":"QA 13c7b48f30bf","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.468192577Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91976809-5be4-4155-8585-f527183e684b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91976809-5be4-4155-8585-f527183e684b
Content-Type: application/json

--- request body ---
{"handle":"qa-743b34b417cf","displayName":"QA 743b34b417cf","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-91976809-5be4-4155-8585-f527183e684b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Location: /v1/accounts/qa-743b34b417cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f276f08-b560-489e-b5d7-a89c211f14eb","handle":"qa-743b34b417cf","displayName":"QA 743b34b417cf","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.513750583Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d9153abe-e629-4f2d-a7b5-81a40ba78f3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9153abe-e629-4f2d-a7b5-81a40ba78f3b
Content-Type: application/json

--- request body ---
{"handle":"qa-13c7b48f30bf","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9153abe-e629-4f2d-a7b5-81a40ba78f3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a39d50a-02c6-4f4e-a943-29717d5f9e09"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a6d4f2fe-0e69-4773-ab6d-17287c3edd4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6d4f2fe-0e69-4773-ab6d-17287c3edd4c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-743b34b417cf","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6d4f2fe-0e69-4773-ab6d-17287c3edd4c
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
Location: /v1/conversations/cnv_42abd027-8c5c-4780-8b18-47aceab2ac8f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_42abd027-8c5c-4780-8b18-47aceab2ac8f","subject":"Error contract","status":"open","region":"eu","participants":["qa-13c7b48f30bf","qa-743b34b417cf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.593026293Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_42abd027-8c5c-4780-8b18-47aceab2ac8f/messages
correlation: qa-a1c0b843-ed0a-4a25-8c28-341fd55ac1b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c0b843-ed0a-4a25-8c28-341fd55ac1b4
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1c0b843-ed0a-4a25-8c28-341fd55ac1b4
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_42abd027-8c5c-4780-8b18-47aceab2ac8f/messages","correlationId":"qa-a1c0b843-ed0a-4a25-8c28-341fd55ac1b4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d6bb8e97-238f-4403-ad37-c2203a4592bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6bb8e97-238f-4403-ad37-c2203a4592bb
Content-Type: application/json

--- request body ---
{"handle":"qa-743b34b417cf","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6bb8e97-238f-4403-ad37-c2203a4592bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f276f08-b560-489e-b5d7-a89c211f14eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-63478346-0722-4c2d-a5a7-ba12f924c025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63478346-0722-4c2d-a5a7-ba12f924c025
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-63478346-0722-4c2d-a5a7-ba12f924c025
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
correlation: qa-8098ea6e-8bb7-4b18-9741-42dde6f589c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8098ea6e-8bb7-4b18-9741-42dde6f589c6
Content-Type: application/json

--- request body ---
{"handle":"qa-743b34b417cf","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8098ea6e-8bb7-4b18-9741-42dde6f589c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8098ea6e-8bb7-4b18-9741-42dde6f589c6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-caea1098-8477-4791-b129-5b441689cff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caea1098-8477-4791-b129-5b441689cff2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-caea1098-8477-4791-b129-5b441689cff2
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
correlation: qa-81ffa46d-9174-46a1-8068-7143129c870d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ffa46d-9174-46a1-8068-7143129c870d
Content-Type: application/json

--- request body ---
{"handle":"qa-13c7b48f30bf","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81ffa46d-9174-46a1-8068-7143129c870d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81ffa46d-9174-46a1-8068-7143129c870d"}
```
