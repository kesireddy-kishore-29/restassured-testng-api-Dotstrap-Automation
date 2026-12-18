# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-7be6d83c-6c23-44a1-a600-c487ac9ab319` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-d6c86a88-f255-4ca6-9e2e-6680702fe3a1` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-362512c0-044d-40cc-b01b-f275a431b5c2` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-9a0f793b-5332-4453-8cb9-afc177a4890a` |
| 5 | `POST /v1/accounts` | 400 | 23 | `qa-c0bbbebd-736e-4a01-9043-56594dc6e973` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-87af6600-ce69-4f30-b8c3-4dc4f6f6e599` |
| 7 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-3ec6fe30-683a-4c2c-ad36-5253193ee526` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-037d5b64-a261-4f2e-ab26-be5768311f50` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-32d4427d-401a-4eef-892c-fc8f8e3f765c` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-17c0fc17-7db7-444a-9b85-0c958f136838` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7be6d83c-6c23-44a1-a600-c487ac9ab319

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7be6d83c-6c23-44a1-a600-c487ac9ab319
Content-Type: application/json

--- request body ---
{"handle":"qa-35a51e291f3f","displayName":"QA 35a51e291f3f","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7be6d83c-6c23-44a1-a600-c487ac9ab319
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-35a51e291f3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ffe9937-1ada-42d9-938b-9a756acd0880","handle":"qa-35a51e291f3f","displayName":"QA 35a51e291f3f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.942630638Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d6c86a88-f255-4ca6-9e2e-6680702fe3a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6c86a88-f255-4ca6-9e2e-6680702fe3a1
Content-Type: application/json

--- request body ---
{"handle":"qa-60b3b97fe434","displayName":"QA 60b3b97fe434","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6c86a88-f255-4ca6-9e2e-6680702fe3a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Location: /v1/accounts/qa-60b3b97fe434
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7deced0e-5e41-4c9d-9bb6-253cb337c2fc","handle":"qa-60b3b97fe434","displayName":"QA 60b3b97fe434","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.997066337Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-362512c0-044d-40cc-b01b-f275a431b5c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362512c0-044d-40cc-b01b-f275a431b5c2
Content-Type: application/json

--- request body ---
{"handle":"qa-35a51e291f3f","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-362512c0-044d-40cc-b01b-f275a431b5c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ffe9937-1ada-42d9-938b-9a756acd0880"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9a0f793b-5332-4453-8cb9-afc177a4890a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a0f793b-5332-4453-8cb9-afc177a4890a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-60b3b97fe434","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a0f793b-5332-4453-8cb9-afc177a4890a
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
Location: /v1/conversations/cnv_4d38b147-1bde-44ca-a3ca-9db81065924d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4d38b147-1bde-44ca-a3ca-9db81065924d","subject":"Error contract","status":"open","region":"eu","participants":["qa-35a51e291f3f","qa-60b3b97fe434"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.039352670Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-c0bbbebd-736e-4a01-9043-56594dc6e973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0bbbebd-736e-4a01-9043-56594dc6e973
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0bbbebd-736e-4a01-9043-56594dc6e973
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-c0bbbebd-736e-4a01-9043-56594dc6e973"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-87af6600-ce69-4f30-b8c3-4dc4f6f6e599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87af6600-ce69-4f30-b8c3-4dc4f6f6e599
Content-Type: application/json

--- request body ---
{"handle":"qa-60b3b97fe434","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-87af6600-ce69-4f30-b8c3-4dc4f6f6e599
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7deced0e-5e41-4c9d-9bb6-253cb337c2fc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ec6fe30-683a-4c2c-ad36-5253193ee526

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ec6fe30-683a-4c2c-ad36-5253193ee526
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ec6fe30-683a-4c2c-ad36-5253193ee526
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
correlation: qa-037d5b64-a261-4f2e-ab26-be5768311f50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037d5b64-a261-4f2e-ab26-be5768311f50
Content-Type: application/json

--- request body ---
{"handle":"qa-60b3b97fe434","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-037d5b64-a261-4f2e-ab26-be5768311f50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-037d5b64-a261-4f2e-ab26-be5768311f50"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32d4427d-401a-4eef-892c-fc8f8e3f765c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32d4427d-401a-4eef-892c-fc8f8e3f765c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32d4427d-401a-4eef-892c-fc8f8e3f765c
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
correlation: qa-17c0fc17-7db7-444a-9b85-0c958f136838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c0fc17-7db7-444a-9b85-0c958f136838
Content-Type: application/json

--- request body ---
{"handle":"qa-35a51e291f3f","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17c0fc17-7db7-444a-9b85-0c958f136838
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17c0fc17-7db7-444a-9b85-0c958f136838"}
```
