# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-e339ef0d-b11d-4087-901c-23d28a431ecf` |
| 2 | `POST /v1/accounts` | 201 | 121 | `qa-b0cb399f-2ac3-4769-8fac-8649d72f9b9d` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-449914bc-22f9-448c-8305-607c5d6119e4` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-ec320d1b-1662-4768-baee-b07eeb10fb0e` |
| 5 | `PATCH /v1/accounts/me` | 422 | 11 | `qa-9c4fb968-360f-4c52-ad6a-4a4eea190b25` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-22f32bee-704d-44c2-bc95-271738ae0920` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f9b8b088-bcdc-4b24-9a33-e4cfc145ddb6` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-c9f9bbc3-6122-4d4e-94f6-f001ce7cca61` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-52e03f5f-a687-444b-b85d-182aeede3b70` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-8ca010d1-fbac-4d38-910e-870bf242c55e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e339ef0d-b11d-4087-901c-23d28a431ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e339ef0d-b11d-4087-901c-23d28a431ecf
Content-Type: application/json

--- request body ---
{"handle":"qa-ec17fb7f1971","displayName":"QA ec17fb7f1971","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e339ef0d-b11d-4087-901c-23d28a431ecf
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
Location: /v1/accounts/qa-ec17fb7f1971
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4609f767-69dc-4b46-ad17-7fbdf9494bfc","handle":"qa-ec17fb7f1971","displayName":"QA ec17fb7f1971","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.987035332Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b0cb399f-2ac3-4769-8fac-8649d72f9b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0cb399f-2ac3-4769-8fac-8649d72f9b9d
Content-Type: application/json

--- request body ---
{"handle":"qa-0d68acab1e6c","displayName":"QA 0d68acab1e6c","password":"****","region":"eu"}

--- response: 201 in 121 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0cb399f-2ac3-4769-8fac-8649d72f9b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Location: /v1/accounts/qa-0d68acab1e6c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a14c68a6-36f2-4743-bfe0-c275ac0a3153","handle":"qa-0d68acab1e6c","displayName":"QA 0d68acab1e6c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.143387632Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-449914bc-22f9-448c-8305-607c5d6119e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-449914bc-22f9-448c-8305-607c5d6119e4
Content-Type: application/json

--- request body ---
{"handle":"qa-ec17fb7f1971","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-449914bc-22f9-448c-8305-607c5d6119e4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4609f767-69dc-4b46-ad17-7fbdf9494bfc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ec320d1b-1662-4768-baee-b07eeb10fb0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec320d1b-1662-4768-baee-b07eeb10fb0e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d68acab1e6c","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec320d1b-1662-4768-baee-b07eeb10fb0e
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
Location: /v1/conversations/cnv_ccc738a9-3102-4d41-bf1a-f159a89c5921
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ccc738a9-3102-4d41-bf1a-f159a89c5921","subject":"Error contract","status":"open","region":"eu","participants":["qa-ec17fb7f1971","qa-0d68acab1e6c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.221342911Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-9c4fb968-360f-4c52-ad6a-4a4eea190b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c4fb968-360f-4c52-ad6a-4a4eea190b25
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c4fb968-360f-4c52-ad6a-4a4eea190b25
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-9c4fb968-360f-4c52-ad6a-4a4eea190b25","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-22f32bee-704d-44c2-bc95-271738ae0920

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f32bee-704d-44c2-bc95-271738ae0920
Content-Type: application/json

--- request body ---
{"handle":"qa-0d68acab1e6c","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-22f32bee-704d-44c2-bc95-271738ae0920
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a14c68a6-36f2-4743-bfe0-c275ac0a3153"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9b8b088-bcdc-4b24-9a33-e4cfc145ddb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b8b088-bcdc-4b24-9a33-e4cfc145ddb6
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9b8b088-bcdc-4b24-9a33-e4cfc145ddb6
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
correlation: qa-c9f9bbc3-6122-4d4e-94f6-f001ce7cca61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f9bbc3-6122-4d4e-94f6-f001ce7cca61
Content-Type: application/json

--- request body ---
{"handle":"qa-0d68acab1e6c","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9f9bbc3-6122-4d4e-94f6-f001ce7cca61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c9f9bbc3-6122-4d4e-94f6-f001ce7cca61"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52e03f5f-a687-444b-b85d-182aeede3b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52e03f5f-a687-444b-b85d-182aeede3b70
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52e03f5f-a687-444b-b85d-182aeede3b70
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
correlation: qa-8ca010d1-fbac-4d38-910e-870bf242c55e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca010d1-fbac-4d38-910e-870bf242c55e
Content-Type: application/json

--- request body ---
{"handle":"qa-ec17fb7f1971","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ca010d1-fbac-4d38-910e-870bf242c55e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ca010d1-fbac-4d38-910e-870bf242c55e"}
```
