# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 576 | `qa-1c07f193-9205-4db3-b8bb-c6cb1f3b065f` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-eefa9295-982e-40cd-8ac7-88416ad08f4d` |
| 3 | `POST /v1/auth/token` | 200 | 82 | `qa-1d9b66d6-4591-4ffb-ab40-e78c7a022c55` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-ade39394-c05d-4e37-a710-d30f646d97e4` |
| 5 | `POST /v1/auth/token` | 400 | 25 | `qa-0507098a-638b-4243-8c51-26a5dae0040b` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-bd3f62f3-95df-41a6-be9b-af958b2e3949` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-e87ab0a1-4f83-4153-aa14-b9545bf78c08` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-e2c82196-6cc9-4139-aa67-569b673b117f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-9ffd9fd2-142c-4223-bacb-9d7a42699806` |
| 10 | `POST /v1/auth/token` | 401 | 45 | `qa-dca4c3dd-38d9-43b0-904d-912cc6b832fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c07f193-9205-4db3-b8bb-c6cb1f3b065f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c07f193-9205-4db3-b8bb-c6cb1f3b065f
Content-Type: application/json

--- request body ---
{"handle":"qa-9464c0536f81","displayName":"QA 9464c0536f81","password":"****","region":"eu"}

--- response: 201 in 576 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c07f193-9205-4db3-b8bb-c6cb1f3b065f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-9464c0536f81
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96ac263a-f162-4c1e-af36-4e665f22bbe5","handle":"qa-9464c0536f81","displayName":"QA 9464c0536f81","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.610987359Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eefa9295-982e-40cd-8ac7-88416ad08f4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eefa9295-982e-40cd-8ac7-88416ad08f4d
Content-Type: application/json

--- request body ---
{"handle":"qa-8c78e8b7428f","displayName":"QA 8c78e8b7428f","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-eefa9295-982e-40cd-8ac7-88416ad08f4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-8c78e8b7428f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_31a5edee-983d-4a02-8122-973bcc0711d9","handle":"qa-8c78e8b7428f","displayName":"QA 8c78e8b7428f","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.933323628Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1d9b66d6-4591-4ffb-ab40-e78c7a022c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d9b66d6-4591-4ffb-ab40-e78c7a022c55
Content-Type: application/json

--- request body ---
{"handle":"qa-9464c0536f81","password":"****"}

--- response: 200 in 82 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d9b66d6-4591-4ffb-ab40-e78c7a022c55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96ac263a-f162-4c1e-af36-4e665f22bbe5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ade39394-c05d-4e37-a710-d30f646d97e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ade39394-c05d-4e37-a710-d30f646d97e4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8c78e8b7428f","subject":"Error contract","message":"Hi"}

--- response: 201 in 60 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ade39394-c05d-4e37-a710-d30f646d97e4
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
Location: /v1/conversations/cnv_0d915d72-c77f-4a78-85df-72acc71c40f1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d915d72-c77f-4a78-85df-72acc71c40f1","subject":"Error contract","status":"open","region":"eu","participants":["qa-9464c0536f81","qa-8c78e8b7428f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.185069153Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0507098a-638b-4243-8c51-26a5dae0040b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0507098a-638b-4243-8c51-26a5dae0040b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0507098a-638b-4243-8c51-26a5dae0040b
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
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-0507098a-638b-4243-8c51-26a5dae0040b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bd3f62f3-95df-41a6-be9b-af958b2e3949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd3f62f3-95df-41a6-be9b-af958b2e3949
Content-Type: application/json

--- request body ---
{"handle":"qa-8c78e8b7428f","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd3f62f3-95df-41a6-be9b-af958b2e3949
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_31a5edee-983d-4a02-8122-973bcc0711d9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e87ab0a1-4f83-4153-aa14-b9545bf78c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e87ab0a1-4f83-4153-aa14-b9545bf78c08
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e87ab0a1-4f83-4153-aa14-b9545bf78c08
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
correlation: qa-e2c82196-6cc9-4139-aa67-569b673b117f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2c82196-6cc9-4139-aa67-569b673b117f
Content-Type: application/json

--- request body ---
{"handle":"qa-8c78e8b7428f","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2c82196-6cc9-4139-aa67-569b673b117f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2c82196-6cc9-4139-aa67-569b673b117f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ffd9fd2-142c-4223-bacb-9d7a42699806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ffd9fd2-142c-4223-bacb-9d7a42699806
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ffd9fd2-142c-4223-bacb-9d7a42699806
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dca4c3dd-38d9-43b0-904d-912cc6b832fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dca4c3dd-38d9-43b0-904d-912cc6b832fc
Content-Type: application/json

--- request body ---
{"handle":"qa-9464c0536f81","password":"****"}

--- response: 401 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dca4c3dd-38d9-43b0-904d-912cc6b832fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dca4c3dd-38d9-43b0-904d-912cc6b832fc"}
```
