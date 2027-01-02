# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-05de9989-37bb-4d21-83a0-f254da8478df` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-f6e7570f-4d80-47a3-82e9-1e9ffa23ada4` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-4f2ce083-2a20-4a5e-a705-df908dc406ca` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-946d7e91-1d42-4c46-bd29-08efc113cbe6` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 8 | `qa-e4353746-291e-4da0-a0af-765cfa8d9d14` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-eafe5ede-05b8-46cb-90a3-8bb87b0331ce` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-05c43d0c-0cf4-442c-901e-ed271fda8cc2` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-fb84bd51-2ccb-4518-80aa-6d63c2cd6e6a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2cd45761-e811-428d-aad0-e41b260f19b7` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-53852914-3133-4f7f-9737-df3cbf0ffd4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05de9989-37bb-4d21-83a0-f254da8478df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05de9989-37bb-4d21-83a0-f254da8478df
Content-Type: application/json

--- request body ---
{"handle":"qa-a5830d97355b","displayName":"QA a5830d97355b","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-05de9989-37bb-4d21-83a0-f254da8478df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Location: /v1/accounts/qa-a5830d97355b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f520cbec-c98d-4f75-b913-96378436e974","handle":"qa-a5830d97355b","displayName":"QA a5830d97355b","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.313198003Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6e7570f-4d80-47a3-82e9-1e9ffa23ada4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6e7570f-4d80-47a3-82e9-1e9ffa23ada4
Content-Type: application/json

--- request body ---
{"handle":"qa-bd0d5c21c14d","displayName":"QA bd0d5c21c14d","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6e7570f-4d80-47a3-82e9-1e9ffa23ada4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Location: /v1/accounts/qa-bd0d5c21c14d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d851ae8-1544-46ef-8980-1fb956ed0099","handle":"qa-bd0d5c21c14d","displayName":"QA bd0d5c21c14d","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.349852581Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4f2ce083-2a20-4a5e-a705-df908dc406ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f2ce083-2a20-4a5e-a705-df908dc406ca
Content-Type: application/json

--- request body ---
{"handle":"qa-a5830d97355b","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f2ce083-2a20-4a5e-a705-df908dc406ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f520cbec-c98d-4f75-b913-96378436e974"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-946d7e91-1d42-4c46-bd29-08efc113cbe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-946d7e91-1d42-4c46-bd29-08efc113cbe6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bd0d5c21c14d","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-946d7e91-1d42-4c46-bd29-08efc113cbe6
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
Location: /v1/conversations/cnv_7be55d48-4530-4da8-bc3d-0c9c8fbf5a8f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7be55d48-4530-4da8-bc3d-0c9c8fbf5a8f","subject":"Error contract","status":"open","region":"eu","participants":["qa-a5830d97355b","qa-bd0d5c21c14d"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.387779016Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7be55d48-4530-4da8-bc3d-0c9c8fbf5a8f/close
correlation: qa-e4353746-291e-4da0-a0af-765cfa8d9d14

--- request headers ---
Accept: application/json
X-Fault-Key: 21990663-effe-4a81-8ca0-616d596b40ac
X-Fault: unavailable-once
X-Correlation-Id: qa-e4353746-291e-4da0-a0af-765cfa8d9d14
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4353746-291e-4da0-a0af-765cfa8d9d14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_7be55d48-4530-4da8-bc3d-0c9c8fbf5a8f/close","correlationId":"qa-e4353746-291e-4da0-a0af-765cfa8d9d14"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eafe5ede-05b8-46cb-90a3-8bb87b0331ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eafe5ede-05b8-46cb-90a3-8bb87b0331ce
Content-Type: application/json

--- request body ---
{"handle":"qa-bd0d5c21c14d","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-eafe5ede-05b8-46cb-90a3-8bb87b0331ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d851ae8-1544-46ef-8980-1fb956ed0099"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05c43d0c-0cf4-442c-901e-ed271fda8cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c43d0c-0cf4-442c-901e-ed271fda8cc2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05c43d0c-0cf4-442c-901e-ed271fda8cc2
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
correlation: qa-fb84bd51-2ccb-4518-80aa-6d63c2cd6e6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb84bd51-2ccb-4518-80aa-6d63c2cd6e6a
Content-Type: application/json

--- request body ---
{"handle":"qa-bd0d5c21c14d","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb84bd51-2ccb-4518-80aa-6d63c2cd6e6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb84bd51-2ccb-4518-80aa-6d63c2cd6e6a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cd45761-e811-428d-aad0-e41b260f19b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd45761-e811-428d-aad0-e41b260f19b7
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cd45761-e811-428d-aad0-e41b260f19b7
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
correlation: qa-53852914-3133-4f7f-9737-df3cbf0ffd4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53852914-3133-4f7f-9737-df3cbf0ffd4f
Content-Type: application/json

--- request body ---
{"handle":"qa-a5830d97355b","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53852914-3133-4f7f-9737-df3cbf0ffd4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53852914-3133-4f7f-9737-df3cbf0ffd4f"}
```
