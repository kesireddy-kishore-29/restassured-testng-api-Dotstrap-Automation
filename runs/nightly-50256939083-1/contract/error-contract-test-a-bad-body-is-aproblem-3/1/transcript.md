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
| 1 | `POST /v1/accounts` | 201 | 487 | `qa-05eaa950-06a7-469f-b1ff-df1bf1f9ae90` |
| 2 | `POST /v1/accounts` | 201 | 70 | `qa-91eb8423-e352-4d54-98d7-ae2afbbf10a9` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-44cd5cc8-8952-45fc-b319-1ddb78c1d349` |
| 4 | `POST /v1/conversations` | 201 | 57 | `qa-cab9e432-6128-491f-8650-3f8bd5c24ca6` |
| 5 | `POST /v1/accounts` | 400 | 6 | `qa-91f955ac-ad7a-42b2-a66e-2d942afdef0a` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-b4817445-642f-467a-8547-320be691b186` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c6dff348-4f34-48d0-aae5-6f654f2bb499` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-f406366b-6e3d-4e32-8abe-a988179827bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-a2015e3a-3dcb-477a-8d35-8d465c171bb6` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-29481c21-dbf2-4f92-877d-d1ba99ce2eb0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05eaa950-06a7-469f-b1ff-df1bf1f9ae90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05eaa950-06a7-469f-b1ff-df1bf1f9ae90
Content-Type: application/json

--- request body ---
{"handle":"qa-fa4d4c8cbbb1","displayName":"QA fa4d4c8cbbb1","password":"****","region":"eu"}

--- response: 201 in 487 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-05eaa950-06a7-469f-b1ff-df1bf1f9ae90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-fa4d4c8cbbb1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8adf1de3-f52c-44bb-81ee-bd6f3c8ce4af","handle":"qa-fa4d4c8cbbb1","displayName":"QA fa4d4c8cbbb1","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.029843007Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91eb8423-e352-4d54-98d7-ae2afbbf10a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91eb8423-e352-4d54-98d7-ae2afbbf10a9
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c09e70146a","displayName":"QA b0c09e70146a","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-91eb8423-e352-4d54-98d7-ae2afbbf10a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-b0c09e70146a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d989585-d89d-4f16-b20d-25b80a86ac2e","handle":"qa-b0c09e70146a","displayName":"QA b0c09e70146a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.338692555Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-44cd5cc8-8952-45fc-b319-1ddb78c1d349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44cd5cc8-8952-45fc-b319-1ddb78c1d349
Content-Type: application/json

--- request body ---
{"handle":"qa-fa4d4c8cbbb1","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-44cd5cc8-8952-45fc-b319-1ddb78c1d349
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8adf1de3-f52c-44bb-81ee-bd6f3c8ce4af"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cab9e432-6128-491f-8650-3f8bd5c24ca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab9e432-6128-491f-8650-3f8bd5c24ca6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0c09e70146a","subject":"Error contract","message":"Hi"}

--- response: 201 in 57 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cab9e432-6128-491f-8650-3f8bd5c24ca6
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
Location: /v1/conversations/cnv_3a5056cf-23b1-4124-8be4-ce6ccaacbc82
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3a5056cf-23b1-4124-8be4-ce6ccaacbc82","subject":"Error contract","status":"open","region":"eu","participants":["qa-fa4d4c8cbbb1","qa-b0c09e70146a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547589148Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-91f955ac-ad7a-42b2-a66e-2d942afdef0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91f955ac-ad7a-42b2-a66e-2d942afdef0a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91f955ac-ad7a-42b2-a66e-2d942afdef0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-91f955ac-ad7a-42b2-a66e-2d942afdef0a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b4817445-642f-467a-8547-320be691b186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4817445-642f-467a-8547-320be691b186
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c09e70146a","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4817445-642f-467a-8547-320be691b186
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d989585-d89d-4f16-b20d-25b80a86ac2e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c6dff348-4f34-48d0-aae5-6f654f2bb499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6dff348-4f34-48d0-aae5-6f654f2bb499
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c6dff348-4f34-48d0-aae5-6f654f2bb499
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
correlation: qa-f406366b-6e3d-4e32-8abe-a988179827bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f406366b-6e3d-4e32-8abe-a988179827bb
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c09e70146a","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f406366b-6e3d-4e32-8abe-a988179827bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f406366b-6e3d-4e32-8abe-a988179827bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2015e3a-3dcb-477a-8d35-8d465c171bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2015e3a-3dcb-477a-8d35-8d465c171bb6
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2015e3a-3dcb-477a-8d35-8d465c171bb6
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
correlation: qa-29481c21-dbf2-4f92-877d-d1ba99ce2eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29481c21-dbf2-4f92-877d-d1ba99ce2eb0
Content-Type: application/json

--- request body ---
{"handle":"qa-fa4d4c8cbbb1","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29481c21-dbf2-4f92-877d-d1ba99ce2eb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29481c21-dbf2-4f92-877d-d1ba99ce2eb0"}
```
