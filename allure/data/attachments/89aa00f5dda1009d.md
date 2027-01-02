# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-b61cb603-7a3a-4c0f-9838-f921bea3b913` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-3fb4ed2c-38f6-4f50-bdc4-5c59dc390357` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-7b055ef4-fdd7-497e-a609-ce7fe2668533` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-6a85cb6e-212d-4353-b26a-cb609f2f1fd9` |
| 5 | `POST /v1/conversations` | 415 | 51 | `qa-1402c2d6-27c5-4940-9a1f-aa2a6c25e5ee` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-07c3b8bd-525f-440a-ac0a-81be82f2f93f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-099e1c8d-fbc0-4a74-a9f7-f33241b30580` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-d65e9b1b-aa01-4bce-af37-3808d50ad164` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-e56aabe9-ef92-4a93-9cc0-df3117e1fde0` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-c5175f3d-5ffd-42c8-ac21-346e2153cdee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b61cb603-7a3a-4c0f-9838-f921bea3b913

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b61cb603-7a3a-4c0f-9838-f921bea3b913
Content-Type: application/json

--- request body ---
{"handle":"qa-eca1c5c267a5","displayName":"QA eca1c5c267a5","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b61cb603-7a3a-4c0f-9838-f921bea3b913
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Location: /v1/accounts/qa-eca1c5c267a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67bc7845-7479-4435-9a88-01f526f666d2","handle":"qa-eca1c5c267a5","displayName":"QA eca1c5c267a5","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.058312538Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3fb4ed2c-38f6-4f50-bdc4-5c59dc390357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb4ed2c-38f6-4f50-bdc4-5c59dc390357
Content-Type: application/json

--- request body ---
{"handle":"qa-ae476147f2df","displayName":"QA ae476147f2df","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fb4ed2c-38f6-4f50-bdc4-5c59dc390357
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Location: /v1/accounts/qa-ae476147f2df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d096cabb-2717-4cf9-9822-caacb0e0c9ff","handle":"qa-ae476147f2df","displayName":"QA ae476147f2df","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.092984650Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7b055ef4-fdd7-497e-a609-ce7fe2668533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b055ef4-fdd7-497e-a609-ce7fe2668533
Content-Type: application/json

--- request body ---
{"handle":"qa-eca1c5c267a5","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b055ef4-fdd7-497e-a609-ce7fe2668533
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67bc7845-7479-4435-9a88-01f526f666d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6a85cb6e-212d-4353-b26a-cb609f2f1fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a85cb6e-212d-4353-b26a-cb609f2f1fd9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ae476147f2df","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a85cb6e-212d-4353-b26a-cb609f2f1fd9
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
Location: /v1/conversations/cnv_2425a1a5-178b-4b82-a299-a56290a9b94c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2425a1a5-178b-4b82-a299-a56290a9b94c","subject":"Error contract","status":"open","region":"eu","participants":["qa-eca1c5c267a5","qa-ae476147f2df"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.162079854Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1402c2d6-27c5-4940-9a1f-aa2a6c25e5ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1402c2d6-27c5-4940-9a1f-aa2a6c25e5ee
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 51 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1402c2d6-27c5-4940-9a1f-aa2a6c25e5ee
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-1402c2d6-27c5-4940-9a1f-aa2a6c25e5ee"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-07c3b8bd-525f-440a-ac0a-81be82f2f93f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07c3b8bd-525f-440a-ac0a-81be82f2f93f
Content-Type: application/json

--- request body ---
{"handle":"qa-ae476147f2df","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-07c3b8bd-525f-440a-ac0a-81be82f2f93f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d096cabb-2717-4cf9-9822-caacb0e0c9ff"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-099e1c8d-fbc0-4a74-a9f7-f33241b30580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-099e1c8d-fbc0-4a74-a9f7-f33241b30580
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-099e1c8d-fbc0-4a74-a9f7-f33241b30580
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
correlation: qa-d65e9b1b-aa01-4bce-af37-3808d50ad164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d65e9b1b-aa01-4bce-af37-3808d50ad164
Content-Type: application/json

--- request body ---
{"handle":"qa-ae476147f2df","password":"****"}

--- response: 401 in 33 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d65e9b1b-aa01-4bce-af37-3808d50ad164
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d65e9b1b-aa01-4bce-af37-3808d50ad164"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e56aabe9-ef92-4a93-9cc0-df3117e1fde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e56aabe9-ef92-4a93-9cc0-df3117e1fde0
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e56aabe9-ef92-4a93-9cc0-df3117e1fde0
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
correlation: qa-c5175f3d-5ffd-42c8-ac21-346e2153cdee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5175f3d-5ffd-42c8-ac21-346e2153cdee
Content-Type: application/json

--- request body ---
{"handle":"qa-eca1c5c267a5","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5175f3d-5ffd-42c8-ac21-346e2153cdee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c5175f3d-5ffd-42c8-ac21-346e2153cdee"}
```
