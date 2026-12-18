# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-ee79e18a-b22a-4a72-843c-198a67941dbe` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-6db79545-9d1a-4683-a041-1d782cc18e47` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-1080d18b-254d-458b-9d75-499739decfaa` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-7b2e71a8-77fa-4bb3-87fb-5b5f684660c9` |
| 5 | `POST /v1/auth/token` | 415 | 45 | `qa-338a4046-d9e1-47b4-b4b7-00090f3553e6` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-2a1140a9-d149-4357-8859-3646087b8cf8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-3bafcceb-6f27-4c4b-ba98-ef83d0cb925d` |
| 8 | `POST /v1/auth/token` | 401 | 46 | `qa-f5f2d011-5258-40d6-af1c-eb9f73a710e7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-c0e506e8-a876-4a58-b449-ded28fc3f6eb` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-03b027fc-5c73-4322-817c-37cc60b615b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ee79e18a-b22a-4a72-843c-198a67941dbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee79e18a-b22a-4a72-843c-198a67941dbe
Content-Type: application/json

--- request body ---
{"handle":"qa-efa97dfc5154","displayName":"QA efa97dfc5154","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee79e18a-b22a-4a72-843c-198a67941dbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-efa97dfc5154
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec7cd797-c171-4dba-adf8-27b3a29d3d24","handle":"qa-efa97dfc5154","displayName":"QA efa97dfc5154","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.298914957Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6db79545-9d1a-4683-a041-1d782cc18e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db79545-9d1a-4683-a041-1d782cc18e47
Content-Type: application/json

--- request body ---
{"handle":"qa-bf72e2f26ae8","displayName":"QA bf72e2f26ae8","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6db79545-9d1a-4683-a041-1d782cc18e47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-bf72e2f26ae8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f6e0fb6e-363c-48e3-bc87-e6c6ae4c2d0e","handle":"qa-bf72e2f26ae8","displayName":"QA bf72e2f26ae8","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.373120405Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1080d18b-254d-458b-9d75-499739decfaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1080d18b-254d-458b-9d75-499739decfaa
Content-Type: application/json

--- request body ---
{"handle":"qa-efa97dfc5154","password":"****"}

--- response: 200 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1080d18b-254d-458b-9d75-499739decfaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec7cd797-c171-4dba-adf8-27b3a29d3d24"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7b2e71a8-77fa-4bb3-87fb-5b5f684660c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b2e71a8-77fa-4bb3-87fb-5b5f684660c9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf72e2f26ae8","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b2e71a8-77fa-4bb3-87fb-5b5f684660c9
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
Location: /v1/conversations/cnv_eecdb3cd-bda7-4396-ac1b-b99b9c69ab97
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eecdb3cd-bda7-4396-ac1b-b99b9c69ab97","subject":"Error contract","status":"open","region":"eu","participants":["qa-efa97dfc5154","qa-bf72e2f26ae8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.534720911Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-338a4046-d9e1-47b4-b4b7-00090f3553e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-338a4046-d9e1-47b4-b4b7-00090f3553e6
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-338a4046-d9e1-47b4-b4b7-00090f3553e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-338a4046-d9e1-47b4-b4b7-00090f3553e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2a1140a9-d149-4357-8859-3646087b8cf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a1140a9-d149-4357-8859-3646087b8cf8
Content-Type: application/json

--- request body ---
{"handle":"qa-bf72e2f26ae8","password":"****"}

--- response: 200 in 47 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a1140a9-d149-4357-8859-3646087b8cf8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f6e0fb6e-363c-48e3-bc87-e6c6ae4c2d0e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3bafcceb-6f27-4c4b-ba98-ef83d0cb925d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bafcceb-6f27-4c4b-ba98-ef83d0cb925d
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3bafcceb-6f27-4c4b-ba98-ef83d0cb925d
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
correlation: qa-f5f2d011-5258-40d6-af1c-eb9f73a710e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5f2d011-5258-40d6-af1c-eb9f73a710e7
Content-Type: application/json

--- request body ---
{"handle":"qa-bf72e2f26ae8","password":"****"}

--- response: 401 in 46 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5f2d011-5258-40d6-af1c-eb9f73a710e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5f2d011-5258-40d6-af1c-eb9f73a710e7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0e506e8-a876-4a58-b449-ded28fc3f6eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e506e8-a876-4a58-b449-ded28fc3f6eb
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0e506e8-a876-4a58-b449-ded28fc3f6eb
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
correlation: qa-03b027fc-5c73-4322-817c-37cc60b615b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b027fc-5c73-4322-817c-37cc60b615b5
Content-Type: application/json

--- request body ---
{"handle":"qa-efa97dfc5154","password":"****"}

--- response: 401 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03b027fc-5c73-4322-817c-37cc60b615b5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03b027fc-5c73-4322-817c-37cc60b615b5"}
```
