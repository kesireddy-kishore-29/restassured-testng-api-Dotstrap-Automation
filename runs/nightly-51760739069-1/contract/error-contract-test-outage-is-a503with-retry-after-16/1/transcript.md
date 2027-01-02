# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-4a7900d0-b1d1-4bc3-8767-992988cacaaa` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-746243fd-4688-4211-9340-f1fb1a8a5d52` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-61a25137-7bef-4728-9328-8553034f369c` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-fc4bcaeb-badc-4960-8254-c776d51fe3b1` |
| 5 | `GET /v1/admin/stats` | 503 | 17 | `qa-6d263580-e539-4a1c-b10a-b13822410807` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-0ed183b2-575b-42c7-9075-898e6f1e01a0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-b3034887-b1e8-4735-8dfc-371ce382bc7a` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-34e77320-d6a6-46dd-aaac-a5fe4c34e10b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-22b600ef-0264-4ec1-9e24-0bed37d1f3dd` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e5741581-dc00-4d97-a9fe-ab0a8dcb13f2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a7900d0-b1d1-4bc3-8767-992988cacaaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a7900d0-b1d1-4bc3-8767-992988cacaaa
Content-Type: application/json

--- request body ---
{"handle":"qa-60405fd1a89f","displayName":"QA 60405fd1a89f","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7900d0-b1d1-4bc3-8767-992988cacaaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Location: /v1/accounts/qa-60405fd1a89f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5218af3b-dc43-4abb-a49f-db41f6ab8793","handle":"qa-60405fd1a89f","displayName":"QA 60405fd1a89f","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.517562790Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-746243fd-4688-4211-9340-f1fb1a8a5d52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-746243fd-4688-4211-9340-f1fb1a8a5d52
Content-Type: application/json

--- request body ---
{"handle":"qa-90733b5561c2","displayName":"QA 90733b5561c2","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-746243fd-4688-4211-9340-f1fb1a8a5d52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Location: /v1/accounts/qa-90733b5561c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_497ea847-747f-41a6-ad64-f859e8478edb","handle":"qa-90733b5561c2","displayName":"QA 90733b5561c2","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.575718371Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-61a25137-7bef-4728-9328-8553034f369c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61a25137-7bef-4728-9328-8553034f369c
Content-Type: application/json

--- request body ---
{"handle":"qa-60405fd1a89f","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-61a25137-7bef-4728-9328-8553034f369c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5218af3b-dc43-4abb-a49f-db41f6ab8793"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fc4bcaeb-badc-4960-8254-c776d51fe3b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc4bcaeb-badc-4960-8254-c776d51fe3b1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-90733b5561c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc4bcaeb-badc-4960-8254-c776d51fe3b1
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
Location: /v1/conversations/cnv_4c7a0853-efd7-460e-b925-8f4e3b2be398
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4c7a0853-efd7-460e-b925-8f4e3b2be398","subject":"Error contract","status":"open","region":"eu","participants":["qa-60405fd1a89f","qa-90733b5561c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.670056994Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-6d263580-e539-4a1c-b10a-b13822410807

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fe72fe15-9e76-4956-8b61-37d9b8a5aa9d
X-Correlation-Id: qa-6d263580-e539-4a1c-b10a-b13822410807
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d263580-e539-4a1c-b10a-b13822410807
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-6d263580-e539-4a1c-b10a-b13822410807"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0ed183b2-575b-42c7-9075-898e6f1e01a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed183b2-575b-42c7-9075-898e6f1e01a0
Content-Type: application/json

--- request body ---
{"handle":"qa-90733b5561c2","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ed183b2-575b-42c7-9075-898e6f1e01a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_497ea847-747f-41a6-ad64-f859e8478edb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3034887-b1e8-4735-8dfc-371ce382bc7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3034887-b1e8-4735-8dfc-371ce382bc7a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3034887-b1e8-4735-8dfc-371ce382bc7a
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
correlation: qa-34e77320-d6a6-46dd-aaac-a5fe4c34e10b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34e77320-d6a6-46dd-aaac-a5fe4c34e10b
Content-Type: application/json

--- request body ---
{"handle":"qa-90733b5561c2","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34e77320-d6a6-46dd-aaac-a5fe4c34e10b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34e77320-d6a6-46dd-aaac-a5fe4c34e10b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22b600ef-0264-4ec1-9e24-0bed37d1f3dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22b600ef-0264-4ec1-9e24-0bed37d1f3dd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22b600ef-0264-4ec1-9e24-0bed37d1f3dd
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
correlation: qa-e5741581-dc00-4d97-a9fe-ab0a8dcb13f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5741581-dc00-4d97-a9fe-ab0a8dcb13f2
Content-Type: application/json

--- request body ---
{"handle":"qa-60405fd1a89f","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5741581-dc00-4d97-a9fe-ab0a8dcb13f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5741581-dc00-4d97-a9fe-ab0a8dcb13f2"}
```
