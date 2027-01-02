# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-01890fb8-e829-4ba4-b635-667bb55bfd4a` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-03a28d77-a97f-4e1e-9e54-8d8df9972638` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-720a2440-9f57-4ce3-89a7-73ceb7605e1d` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-4610e0a0-2b26-4abd-b746-39291e34e3ac` |
| 5 | `GET /v1/conversations` | 503 | 13 | `qa-f5ee2ef9-c19a-4861-849a-408a30b898fd` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-5a108d9f-f0c8-4afa-a11b-6836b3c0ebe8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-95837de6-9a54-4f18-b14a-5495a8ab09da` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-d437d932-a4c5-4888-912a-450603970281` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-23926de5-97fe-433f-ab78-03d6be36c971` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-f597e879-c8f7-4e81-9739-382a443dd3d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-01890fb8-e829-4ba4-b635-667bb55bfd4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01890fb8-e829-4ba4-b635-667bb55bfd4a
Content-Type: application/json

--- request body ---
{"handle":"qa-7b19c92ac0ff","displayName":"QA 7b19c92ac0ff","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-01890fb8-e829-4ba4-b635-667bb55bfd4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Location: /v1/accounts/qa-7b19c92ac0ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebb0244d-925e-49bf-af7e-cb9581550425","handle":"qa-7b19c92ac0ff","displayName":"QA 7b19c92ac0ff","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.467554951Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-03a28d77-a97f-4e1e-9e54-8d8df9972638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03a28d77-a97f-4e1e-9e54-8d8df9972638
Content-Type: application/json

--- request body ---
{"handle":"qa-82e75ed77542","displayName":"QA 82e75ed77542","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-03a28d77-a97f-4e1e-9e54-8d8df9972638
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Location: /v1/accounts/qa-82e75ed77542
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a38c948-b3e5-4d9f-9310-2850cba41ad3","handle":"qa-82e75ed77542","displayName":"QA 82e75ed77542","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.519201602Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-720a2440-9f57-4ce3-89a7-73ceb7605e1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-720a2440-9f57-4ce3-89a7-73ceb7605e1d
Content-Type: application/json

--- request body ---
{"handle":"qa-7b19c92ac0ff","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-720a2440-9f57-4ce3-89a7-73ceb7605e1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebb0244d-925e-49bf-af7e-cb9581550425"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4610e0a0-2b26-4abd-b746-39291e34e3ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4610e0a0-2b26-4abd-b746-39291e34e3ac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-82e75ed77542","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4610e0a0-2b26-4abd-b746-39291e34e3ac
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
Location: /v1/conversations/cnv_39cf2051-ccc2-432b-931c-5d556e9b431f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_39cf2051-ccc2-432b-931c-5d556e9b431f","subject":"Error contract","status":"open","region":"eu","participants":["qa-7b19c92ac0ff","qa-82e75ed77542"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.603148283Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-f5ee2ef9-c19a-4861-849a-408a30b898fd

--- request headers ---
Accept: application/json
X-Fault-Key: 2df3348a-bb92-4e38-a27c-9311bc6c7eff
X-Fault: unavailable-once
X-Correlation-Id: qa-f5ee2ef9-c19a-4861-849a-408a30b898fd
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5ee2ef9-c19a-4861-849a-408a30b898fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-f5ee2ef9-c19a-4861-849a-408a30b898fd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5a108d9f-f0c8-4afa-a11b-6836b3c0ebe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a108d9f-f0c8-4afa-a11b-6836b3c0ebe8
Content-Type: application/json

--- request body ---
{"handle":"qa-82e75ed77542","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a108d9f-f0c8-4afa-a11b-6836b3c0ebe8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a38c948-b3e5-4d9f-9310-2850cba41ad3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95837de6-9a54-4f18-b14a-5495a8ab09da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95837de6-9a54-4f18-b14a-5495a8ab09da
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95837de6-9a54-4f18-b14a-5495a8ab09da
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
correlation: qa-d437d932-a4c5-4888-912a-450603970281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d437d932-a4c5-4888-912a-450603970281
Content-Type: application/json

--- request body ---
{"handle":"qa-82e75ed77542","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d437d932-a4c5-4888-912a-450603970281
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d437d932-a4c5-4888-912a-450603970281"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23926de5-97fe-433f-ab78-03d6be36c971

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23926de5-97fe-433f-ab78-03d6be36c971
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23926de5-97fe-433f-ab78-03d6be36c971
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
correlation: qa-f597e879-c8f7-4e81-9739-382a443dd3d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f597e879-c8f7-4e81-9739-382a443dd3d4
Content-Type: application/json

--- request body ---
{"handle":"qa-7b19c92ac0ff","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f597e879-c8f7-4e81-9739-382a443dd3d4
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f597e879-c8f7-4e81-9739-382a443dd3d4"}
```
