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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-718d2965-4449-4ce0-a5c2-12e119c7238a` |
| 2 | `POST /v1/accounts` | 201 | 66 | `qa-59af5f2f-eaa4-4a2c-ad57-f121efb67f49` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-8440cc8d-583d-4488-ba4e-3355b1a20137` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-a257efb0-9062-4965-9b46-b495b8bf29c0` |
| 5 | `POST /v1/accounts` | 422 | 32 | `qa-1131de4d-e846-4c8d-ac18-87b8d211599b` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-faf27529-f20e-43b2-8766-c0fc9680be0c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-b52ceac4-4b82-450d-b57c-e81872e97e12` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-e3ee6ea0-236d-48e1-9962-5dff91070671` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-cc06c2c0-916c-4185-b281-76d75657e2b9` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-8397381f-617c-419a-9e93-98177e99301d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-718d2965-4449-4ce0-a5c2-12e119c7238a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-718d2965-4449-4ce0-a5c2-12e119c7238a
Content-Type: application/json

--- request body ---
{"handle":"qa-38b8c7cc39d9","displayName":"QA 38b8c7cc39d9","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-718d2965-4449-4ce0-a5c2-12e119c7238a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Location: /v1/accounts/qa-38b8c7cc39d9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb43e692-1a71-4283-88b5-03325a4abb80","handle":"qa-38b8c7cc39d9","displayName":"QA 38b8c7cc39d9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.487408220Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-59af5f2f-eaa4-4a2c-ad57-f121efb67f49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59af5f2f-eaa4-4a2c-ad57-f121efb67f49
Content-Type: application/json

--- request body ---
{"handle":"qa-8cb6daab2b24","displayName":"QA 8cb6daab2b24","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-59af5f2f-eaa4-4a2c-ad57-f121efb67f49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-8cb6daab2b24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b1edbbb-6ca6-4a76-90ab-c243d7d00ca3","handle":"qa-8cb6daab2b24","displayName":"QA 8cb6daab2b24","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.595438032Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8440cc8d-583d-4488-ba4e-3355b1a20137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8440cc8d-583d-4488-ba4e-3355b1a20137
Content-Type: application/json

--- request body ---
{"handle":"qa-38b8c7cc39d9","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8440cc8d-583d-4488-ba4e-3355b1a20137
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb43e692-1a71-4283-88b5-03325a4abb80"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a257efb0-9062-4965-9b46-b495b8bf29c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a257efb0-9062-4965-9b46-b495b8bf29c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8cb6daab2b24","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a257efb0-9062-4965-9b46-b495b8bf29c0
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
Location: /v1/conversations/cnv_566247a0-0f32-4dc8-99d2-62e4f3a5722d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_566247a0-0f32-4dc8-99d2-62e4f3a5722d","subject":"Error contract","status":"open","region":"eu","participants":["qa-38b8c7cc39d9","qa-8cb6daab2b24"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.672321562Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-1131de4d-e846-4c8d-ac18-87b8d211599b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1131de4d-e846-4c8d-ac18-87b8d211599b
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1131de4d-e846-4c8d-ac18-87b8d211599b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-1131de4d-e846-4c8d-ac18-87b8d211599b","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-faf27529-f20e-43b2-8766-c0fc9680be0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faf27529-f20e-43b2-8766-c0fc9680be0c
Content-Type: application/json

--- request body ---
{"handle":"qa-8cb6daab2b24","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-faf27529-f20e-43b2-8766-c0fc9680be0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b1edbbb-6ca6-4a76-90ab-c243d7d00ca3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b52ceac4-4b82-450d-b57c-e81872e97e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b52ceac4-4b82-450d-b57c-e81872e97e12
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b52ceac4-4b82-450d-b57c-e81872e97e12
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
correlation: qa-e3ee6ea0-236d-48e1-9962-5dff91070671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3ee6ea0-236d-48e1-9962-5dff91070671
Content-Type: application/json

--- request body ---
{"handle":"qa-8cb6daab2b24","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3ee6ea0-236d-48e1-9962-5dff91070671
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3ee6ea0-236d-48e1-9962-5dff91070671"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc06c2c0-916c-4185-b281-76d75657e2b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc06c2c0-916c-4185-b281-76d75657e2b9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc06c2c0-916c-4185-b281-76d75657e2b9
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
correlation: qa-8397381f-617c-419a-9e93-98177e99301d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8397381f-617c-419a-9e93-98177e99301d
Content-Type: application/json

--- request body ---
{"handle":"qa-38b8c7cc39d9","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8397381f-617c-419a-9e93-98177e99301d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8397381f-617c-419a-9e93-98177e99301d"}
```
