# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-6b7a9155-18e5-4479-9f3e-dfe5e9d99f13` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-b4d56523-ae07-43aa-bd6e-92236090d934` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-0dbccace-2848-4983-8496-46d93246c8ec` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-d7574cdd-76b4-4564-9b5e-8c16aecf8a73` |
| 5 | `POST /v1/conversations` | 503 | 22 | `qa-b7f345a2-152c-4bc1-a351-d3723f824153` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-a43ca767-f2cc-4aa0-aeca-87cb997f0992` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-01bd0760-3f14-4e9c-90eb-40570bccba8d` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-e279c32f-570e-4977-9369-6bfdd55cc478` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-416f828b-f031-4d0a-8086-5730f38de133` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-6e77a2a4-6838-4c08-a8c0-4a521756ba10` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b7a9155-18e5-4479-9f3e-dfe5e9d99f13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b7a9155-18e5-4479-9f3e-dfe5e9d99f13
Content-Type: application/json

--- request body ---
{"handle":"qa-cd36096a9ef1","displayName":"QA cd36096a9ef1","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b7a9155-18e5-4479-9f3e-dfe5e9d99f13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Location: /v1/accounts/qa-cd36096a9ef1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c92024f-16ce-4fc8-aceb-55c183fd9782","handle":"qa-cd36096a9ef1","displayName":"QA cd36096a9ef1","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.464014877Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b4d56523-ae07-43aa-bd6e-92236090d934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d56523-ae07-43aa-bd6e-92236090d934
Content-Type: application/json

--- request body ---
{"handle":"qa-a931830b0859","displayName":"QA a931830b0859","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4d56523-ae07-43aa-bd6e-92236090d934
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 9
Location: /v1/accounts/qa-a931830b0859
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d25c5d62-82e4-411d-add5-9b55d41591fa","handle":"qa-a931830b0859","displayName":"QA a931830b0859","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.517416275Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0dbccace-2848-4983-8496-46d93246c8ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dbccace-2848-4983-8496-46d93246c8ec
Content-Type: application/json

--- request body ---
{"handle":"qa-cd36096a9ef1","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dbccace-2848-4983-8496-46d93246c8ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c92024f-16ce-4fc8-aceb-55c183fd9782"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d7574cdd-76b4-4564-9b5e-8c16aecf8a73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7574cdd-76b4-4564-9b5e-8c16aecf8a73
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a931830b0859","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7574cdd-76b4-4564-9b5e-8c16aecf8a73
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
Location: /v1/conversations/cnv_e8ead813-b830-464a-a354-1bd7b8abb6a9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e8ead813-b830-464a-a354-1bd7b8abb6a9","subject":"Error contract","status":"open","region":"eu","participants":["qa-cd36096a9ef1","qa-a931830b0859"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.626078262Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b7f345a2-152c-4bc1-a351-d3723f824153

--- request headers ---
Accept: application/json
X-Fault-Key: 7404b73b-c67e-4520-a79c-da2f46bb85e1
X-Fault: unavailable-once
X-Correlation-Id: qa-b7f345a2-152c-4bc1-a351-d3723f824153
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd36096a9ef1","subject":"Probe","message":"Hi"}

--- response: 503 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7f345a2-152c-4bc1-a351-d3723f824153
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-b7f345a2-152c-4bc1-a351-d3723f824153"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a43ca767-f2cc-4aa0-aeca-87cb997f0992

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a43ca767-f2cc-4aa0-aeca-87cb997f0992
Content-Type: application/json

--- request body ---
{"handle":"qa-a931830b0859","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a43ca767-f2cc-4aa0-aeca-87cb997f0992
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d25c5d62-82e4-411d-add5-9b55d41591fa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01bd0760-3f14-4e9c-90eb-40570bccba8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01bd0760-3f14-4e9c-90eb-40570bccba8d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01bd0760-3f14-4e9c-90eb-40570bccba8d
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
correlation: qa-e279c32f-570e-4977-9369-6bfdd55cc478

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e279c32f-570e-4977-9369-6bfdd55cc478
Content-Type: application/json

--- request body ---
{"handle":"qa-a931830b0859","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e279c32f-570e-4977-9369-6bfdd55cc478
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e279c32f-570e-4977-9369-6bfdd55cc478"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-416f828b-f031-4d0a-8086-5730f38de133

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-416f828b-f031-4d0a-8086-5730f38de133
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-416f828b-f031-4d0a-8086-5730f38de133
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
correlation: qa-6e77a2a4-6838-4c08-a8c0-4a521756ba10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e77a2a4-6838-4c08-a8c0-4a521756ba10
Content-Type: application/json

--- request body ---
{"handle":"qa-cd36096a9ef1","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e77a2a4-6838-4c08-a8c0-4a521756ba10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e77a2a4-6838-4c08-a8c0-4a521756ba10"}
```
