# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-9667317a-b0d4-43b9-bb51-65733c98dc15` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-05cbdb4d-60cf-4661-aecf-c184af8e2b84` |
| 3 | `POST /v1/accounts` | 201 | 34 | `qa-dac238ce-327e-4c71-b08b-e8df8a031034` |
| 4 | `POST /v1/auth/token` | 200 | 40 | `qa-79c4d750-9e0d-4b9a-a5c3-f06b0cfc1eb5` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-52fd6708-91fa-4257-bc1a-c72c6634cfe5` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-50939ce1-2cd4-452f-8694-81c51103f158` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 10 | `qa-dbfeecfc-aa76-439f-ad49-40dcf0845305` |
| 8 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-09bc142c-5814-4a47-bbb7-69bea7d6b2db` |
| 9 | `POST /v1/auth/token` | 401 | 31 | `qa-2126e4a7-6e64-4789-bbdc-c8b822ba5ab1` |
| 10 | `POST /v1/auth/token` | 200 | 49 | `qa-f80b9fe5-92d7-4539-b6a0-fea3289bb3eb` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-1059de45-0a73-47af-b42f-5d8d9fd672bb` |
| 12 | `POST /v1/auth/token` | 401 | 40 | `qa-cb437dbd-3c63-4b44-8218-d1ed23208492` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-bf31a91e-4c39-4b43-b2ea-374a481fb2b8` |
| 14 | `POST /v1/auth/token` | 401 | 21 | `qa-d8422a0b-c076-4467-a20d-bfb446b28266` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9667317a-b0d4-43b9-bb51-65733c98dc15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9667317a-b0d4-43b9-bb51-65733c98dc15
Content-Type: application/json

--- request body ---
{"handle":"qa-e645b101bf6d","displayName":"QA e645b101bf6d","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-9667317a-b0d4-43b9-bb51-65733c98dc15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Location: /v1/accounts/qa-e645b101bf6d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08ede46a-747f-4dcb-8860-fa0503ab8da1","handle":"qa-e645b101bf6d","displayName":"QA e645b101bf6d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.502471403Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-05cbdb4d-60cf-4661-aecf-c184af8e2b84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05cbdb4d-60cf-4661-aecf-c184af8e2b84
Content-Type: application/json

--- request body ---
{"handle":"qa-41bed9432956","displayName":"QA 41bed9432956","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-05cbdb4d-60cf-4661-aecf-c184af8e2b84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-41bed9432956
X-Served-Region: eu
Content-Length: 181

{"id":"acc_927c008c-dab3-446f-88ad-74509a644f55","handle":"qa-41bed9432956","displayName":"QA 41bed9432956","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.554090314Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-dac238ce-327e-4c71-b08b-e8df8a031034

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dac238ce-327e-4c71-b08b-e8df8a031034
Content-Type: application/json

--- request body ---
{"handle":"qa-01267f53d961","displayName":"QA 01267f53d961","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-dac238ce-327e-4c71-b08b-e8df8a031034
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-01267f53d961
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee09252a-10b3-41a3-8071-d60ef05c0bfa","handle":"qa-01267f53d961","displayName":"QA 01267f53d961","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.618241834Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-79c4d750-9e0d-4b9a-a5c3-f06b0cfc1eb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79c4d750-9e0d-4b9a-a5c3-f06b0cfc1eb5
Content-Type: application/json

--- request body ---
{"handle":"qa-e645b101bf6d","password":"****"}

--- response: 200 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-79c4d750-9e0d-4b9a-a5c3-f06b0cfc1eb5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08ede46a-747f-4dcb-8860-fa0503ab8da1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-52fd6708-91fa-4257-bc1a-c72c6634cfe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52fd6708-91fa-4257-bc1a-c72c6634cfe5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-41bed9432956","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-52fd6708-91fa-4257-bc1a-c72c6634cfe5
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
Location: /v1/conversations/cnv_dd84c57e-7799-41d8-bbb1-a411d77ed169
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dd84c57e-7799-41d8-bbb1-a411d77ed169","subject":"Error contract","status":"open","region":"eu","participants":["qa-e645b101bf6d","qa-41bed9432956"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.716568129Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-50939ce1-2cd4-452f-8694-81c51103f158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50939ce1-2cd4-452f-8694-81c51103f158
Content-Type: application/json

--- request body ---
{"handle":"qa-01267f53d961","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-50939ce1-2cd4-452f-8694-81c51103f158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee09252a-10b3-41a3-8071-d60ef05c0bfa"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_dd84c57e-7799-41d8-bbb1-a411d77ed169/messages
correlation: qa-dbfeecfc-aa76-439f-ad49-40dcf0845305

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbfeecfc-aa76-439f-ad49-40dcf0845305
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbfeecfc-aa76-439f-ad49-40dcf0845305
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_dd84c57e-7799-41d8-bbb1-a411d77ed169/messages","correlationId":"qa-dbfeecfc-aa76-439f-ad49-40dcf0845305"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09bc142c-5814-4a47-bbb7-69bea7d6b2db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09bc142c-5814-4a47-bbb7-69bea7d6b2db
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09bc142c-5814-4a47-bbb7-69bea7d6b2db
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-2126e4a7-6e64-4789-bbdc-c8b822ba5ab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2126e4a7-6e64-4789-bbdc-c8b822ba5ab1
Content-Type: application/json

--- request body ---
{"handle":"qa-01267f53d961","password":"****"}

--- response: 401 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2126e4a7-6e64-4789-bbdc-c8b822ba5ab1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2126e4a7-6e64-4789-bbdc-c8b822ba5ab1"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f80b9fe5-92d7-4539-b6a0-fea3289bb3eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f80b9fe5-92d7-4539-b6a0-fea3289bb3eb
Content-Type: application/json

--- request body ---
{"handle":"qa-41bed9432956","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f80b9fe5-92d7-4539-b6a0-fea3289bb3eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_927c008c-dab3-446f-88ad-74509a644f55"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1059de45-0a73-47af-b42f-5d8d9fd672bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1059de45-0a73-47af-b42f-5d8d9fd672bb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1059de45-0a73-47af-b42f-5d8d9fd672bb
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-cb437dbd-3c63-4b44-8218-d1ed23208492

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb437dbd-3c63-4b44-8218-d1ed23208492
Content-Type: application/json

--- request body ---
{"handle":"qa-41bed9432956","password":"****"}

--- response: 401 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb437dbd-3c63-4b44-8218-d1ed23208492
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb437dbd-3c63-4b44-8218-d1ed23208492"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf31a91e-4c39-4b43-b2ea-374a481fb2b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf31a91e-4c39-4b43-b2ea-374a481fb2b8
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf31a91e-4c39-4b43-b2ea-374a481fb2b8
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-d8422a0b-c076-4467-a20d-bfb446b28266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8422a0b-c076-4467-a20d-bfb446b28266
Content-Type: application/json

--- request body ---
{"handle":"qa-e645b101bf6d","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8422a0b-c076-4467-a20d-bfb446b28266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8422a0b-c076-4467-a20d-bfb446b28266"}
```
