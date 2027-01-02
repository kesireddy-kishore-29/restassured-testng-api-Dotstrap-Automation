# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 412 | `qa-d1c04fe1-00b4-490a-99ec-a2441dd7f9cf` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-2a751ebf-eafc-4bd3-a7a1-f8c98e0c05e9` |
| 3 | `GET /v1/conversations/{id}` | 404 | 93 | `qa-89fc4592-2649-41ff-8ec2-933ddb01a3f3` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 15 | `qa-e66c721c-92a6-4d8a-9266-d802bb8b6bf2` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e761baf4-3e61-453c-9cfe-abed70d1dad4` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-75699531-3533-4346-954a-8344e037fe62` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d1c04fe1-00b4-490a-99ec-a2441dd7f9cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c04fe1-00b4-490a-99ec-a2441dd7f9cf
Content-Type: application/json

--- request body ---
{"handle":"qa-bd5ab67baded","displayName":"QA bd5ab67baded","password":"****","region":"eu"}

--- response: 201 in 412 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1c04fe1-00b4-490a-99ec-a2441dd7f9cf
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
Location: /v1/accounts/qa-bd5ab67baded
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8187a3ef-43b6-4be0-827e-66b5840be9b6","handle":"qa-bd5ab67baded","displayName":"QA bd5ab67baded","region":"eu","role":"user","createdAt":"2027-01-02T09:19:40.309585796Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2a751ebf-eafc-4bd3-a7a1-f8c98e0c05e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a751ebf-eafc-4bd3-a7a1-f8c98e0c05e9
Content-Type: application/json

--- request body ---
{"handle":"qa-bd5ab67baded","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a751ebf-eafc-4bd3-a7a1-f8c98e0c05e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8187a3ef-43b6-4be0-827e-66b5840be9b6"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-89fc4592-2649-41ff-8ec2-933ddb01a3f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fc4592-2649-41ff-8ec2-933ddb01a3f3
Content-Type: application/json

--- response: 404 in 93 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89fc4592-2649-41ff-8ec2-933ddb01a3f3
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-89fc4592-2649-41ff-8ec2-933ddb01a3f3"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-e66c721c-92a6-4d8a-9266-d802bb8b6bf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e66c721c-92a6-4d8a-9266-d802bb8b6bf2
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e66c721c-92a6-4d8a-9266-d802bb8b6bf2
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-e66c721c-92a6-4d8a-9266-d802bb8b6bf2"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e761baf4-3e61-453c-9cfe-abed70d1dad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e761baf4-3e61-453c-9cfe-abed70d1dad4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e761baf4-3e61-453c-9cfe-abed70d1dad4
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-75699531-3533-4346-954a-8344e037fe62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75699531-3533-4346-954a-8344e037fe62
Content-Type: application/json

--- request body ---
{"handle":"qa-bd5ab67baded","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75699531-3533-4346-954a-8344e037fe62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75699531-3533-4346-954a-8344e037fe62"}
```
