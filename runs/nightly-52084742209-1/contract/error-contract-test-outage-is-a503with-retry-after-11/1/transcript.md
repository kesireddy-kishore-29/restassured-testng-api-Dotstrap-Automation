# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-87ac8eec-e65b-4e9d-b22b-dcf6143c4d06` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-5d50eb3f-61d4-47a7-a465-de4c992ce9c7` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-a4016911-542e-4670-a52b-042f09559cd3` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-c0123111-158f-4626-b52e-afcfad3338f9` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 8 | `qa-33279a8d-2903-4fc9-a14d-9892856946bf` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-96d35fa4-0934-4404-be48-77bec7569225` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-fce28123-41da-42ef-98dc-1397b08f09de` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-b2813222-9d7b-4a02-8963-9c53ce07bcdd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-9e13f3f9-647b-4c99-8c7e-79f821f2160e` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-cb85ee71-d976-42db-81fb-1ae18aafd008` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-87ac8eec-e65b-4e9d-b22b-dcf6143c4d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ac8eec-e65b-4e9d-b22b-dcf6143c4d06
Content-Type: application/json

--- request body ---
{"handle":"qa-4621327a1726","displayName":"QA 4621327a1726","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-87ac8eec-e65b-4e9d-b22b-dcf6143c4d06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-4621327a1726
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7591b26e-c1e3-4fea-9ef7-e7a640bf613f","handle":"qa-4621327a1726","displayName":"QA 4621327a1726","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.977665378Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d50eb3f-61d4-47a7-a465-de4c992ce9c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d50eb3f-61d4-47a7-a465-de4c992ce9c7
Content-Type: application/json

--- request body ---
{"handle":"qa-35fcc337b2e4","displayName":"QA 35fcc337b2e4","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d50eb3f-61d4-47a7-a465-de4c992ce9c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Location: /v1/accounts/qa-35fcc337b2e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e347f0b-cc35-4205-8cb0-5fa3a69b1941","handle":"qa-35fcc337b2e4","displayName":"QA 35fcc337b2e4","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.997591446Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4016911-542e-4670-a52b-042f09559cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4016911-542e-4670-a52b-042f09559cd3
Content-Type: application/json

--- request body ---
{"handle":"qa-4621327a1726","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4016911-542e-4670-a52b-042f09559cd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7591b26e-c1e3-4fea-9ef7-e7a640bf613f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c0123111-158f-4626-b52e-afcfad3338f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0123111-158f-4626-b52e-afcfad3338f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35fcc337b2e4","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0123111-158f-4626-b52e-afcfad3338f9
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
Location: /v1/conversations/cnv_8aac9bd3-f139-4768-b81e-868b87d987a8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8aac9bd3-f139-4768-b81e-868b87d987a8","subject":"Error contract","status":"open","region":"eu","participants":["qa-4621327a1726","qa-35fcc337b2e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.052424071Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8aac9bd3-f139-4768-b81e-868b87d987a8/read
correlation: qa-33279a8d-2903-4fc9-a14d-9892856946bf

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4b08bd27-e05e-4a1f-8502-5f08d3009f46
X-Correlation-Id: qa-33279a8d-2903-4fc9-a14d-9892856946bf
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33279a8d-2903-4fc9-a14d-9892856946bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_8aac9bd3-f139-4768-b81e-868b87d987a8/read","correlationId":"qa-33279a8d-2903-4fc9-a14d-9892856946bf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-96d35fa4-0934-4404-be48-77bec7569225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d35fa4-0934-4404-be48-77bec7569225
Content-Type: application/json

--- request body ---
{"handle":"qa-35fcc337b2e4","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-96d35fa4-0934-4404-be48-77bec7569225
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e347f0b-cc35-4205-8cb0-5fa3a69b1941"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fce28123-41da-42ef-98dc-1397b08f09de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fce28123-41da-42ef-98dc-1397b08f09de
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fce28123-41da-42ef-98dc-1397b08f09de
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
correlation: qa-b2813222-9d7b-4a02-8963-9c53ce07bcdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2813222-9d7b-4a02-8963-9c53ce07bcdd
Content-Type: application/json

--- request body ---
{"handle":"qa-35fcc337b2e4","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2813222-9d7b-4a02-8963-9c53ce07bcdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2813222-9d7b-4a02-8963-9c53ce07bcdd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e13f3f9-647b-4c99-8c7e-79f821f2160e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e13f3f9-647b-4c99-8c7e-79f821f2160e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e13f3f9-647b-4c99-8c7e-79f821f2160e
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
correlation: qa-cb85ee71-d976-42db-81fb-1ae18aafd008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb85ee71-d976-42db-81fb-1ae18aafd008
Content-Type: application/json

--- request body ---
{"handle":"qa-4621327a1726","password":"****"}

--- response: 401 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb85ee71-d976-42db-81fb-1ae18aafd008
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb85ee71-d976-42db-81fb-1ae18aafd008"}
```
