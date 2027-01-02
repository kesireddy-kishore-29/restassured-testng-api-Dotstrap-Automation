# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 5 | `qa-cbec274d-53ff-464a-b0e3-5d3f3e083d26` |
| 2 | `POST /v1/accounts` | 201 | 5 | `qa-1e02be90-221b-445d-b7c5-47a93746b8b4` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-c4526dab-e46b-46f4-9a05-bbd73a4c4ce5` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-71d4848b-6e7e-468a-ae0d-1a30f0bbcd47` |
| 5 | `POST /v1/auth/token` | 200 | 16 | `qa-1e5ece4a-fd1b-4ef7-855f-f645088672a9` |
| 6 | `GET /v1/admin/stats` | 200 | 14 | `qa-cec30f0b-ae39-47ad-96de-1c4a5544c1cd` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-6c408aff-bf8a-4355-a6db-4cf85a408cf6` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e63a25c4-9df9-4289-86e1-ab4d5179a9ec` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-c7ca6e57-e843-4cd3-9d91-e553aa1892a8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0de4b94c-5075-4067-87dd-51d1642680d4` |
| 11 | `POST /v1/auth/token` | 401 | 15 | `qa-9df77a48-2e82-493a-92e7-32d0d8b4de81` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbec274d-53ff-464a-b0e3-5d3f3e083d26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbec274d-53ff-464a-b0e3-5d3f3e083d26
Content-Type: application/json

--- request body ---
{"handle":"qa-4ea1574b569b","displayName":"QA 4ea1574b569b","password":"****","region":"eu"}

--- response: 201 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbec274d-53ff-464a-b0e3-5d3f3e083d26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 8
Location: /v1/accounts/qa-4ea1574b569b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c26026f8-91e7-4a4e-9a5e-25550990de41","handle":"qa-4ea1574b569b","displayName":"QA 4ea1574b569b","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.850489681Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1e02be90-221b-445d-b7c5-47a93746b8b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e02be90-221b-445d-b7c5-47a93746b8b4
Content-Type: application/json

--- request body ---
{"handle":"qa-ea0caab05982","displayName":"QA ea0caab05982","password":"****","region":"eu"}

--- response: 201 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e02be90-221b-445d-b7c5-47a93746b8b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 8
Location: /v1/accounts/qa-ea0caab05982
X-Served-Region: eu
Content-Length: 181

{"id":"acc_faa7d0be-a876-439e-a56a-e6baa5a71bcc","handle":"qa-ea0caab05982","displayName":"QA ea0caab05982","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.862363366Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c4526dab-e46b-46f4-9a05-bbd73a4c4ce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4526dab-e46b-46f4-9a05-bbd73a4c4ce5
Content-Type: application/json

--- request body ---
{"handle":"qa-4ea1574b569b","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4526dab-e46b-46f4-9a05-bbd73a4c4ce5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c26026f8-91e7-4a4e-9a5e-25550990de41"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-71d4848b-6e7e-468a-ae0d-1a30f0bbcd47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71d4848b-6e7e-468a-ae0d-1a30f0bbcd47
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ea0caab05982","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-71d4848b-6e7e-468a-ae0d-1a30f0bbcd47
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
Location: /v1/conversations/cnv_b1a95771-488d-4cdd-9b26-ee2e23440ae8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b1a95771-488d-4cdd-9b26-ee2e23440ae8","subject":"Error contract","status":"open","region":"eu","participants":["qa-4ea1574b569b","qa-ea0caab05982"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.903105023Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1e5ece4a-fd1b-4ef7-855f-f645088672a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e5ece4a-fd1b-4ef7-855f-f645088672a9
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e5ece4a-fd1b-4ef7-855f-f645088672a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2695491-bfd2-4a55-b525-e6c3bc1518bf"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-cec30f0b-ae39-47ad-96de-1c4a5544c1cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cec30f0b-ae39-47ad-96de-1c4a5544c1cd
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cec30f0b-ae39-47ad-96de-1c4a5544c1cd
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
Content-Length: 46

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6c408aff-bf8a-4355-a6db-4cf85a408cf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c408aff-bf8a-4355-a6db-4cf85a408cf6
Content-Type: application/json

--- request body ---
{"handle":"qa-ea0caab05982","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c408aff-bf8a-4355-a6db-4cf85a408cf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_faa7d0be-a876-439e-a56a-e6baa5a71bcc"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e63a25c4-9df9-4289-86e1-ab4d5179a9ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e63a25c4-9df9-4289-86e1-ab4d5179a9ec
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e63a25c4-9df9-4289-86e1-ab4d5179a9ec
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-c7ca6e57-e843-4cd3-9d91-e553aa1892a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ca6e57-e843-4cd3-9d91-e553aa1892a8
Content-Type: application/json

--- request body ---
{"handle":"qa-ea0caab05982","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7ca6e57-e843-4cd3-9d91-e553aa1892a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7ca6e57-e843-4cd3-9d91-e553aa1892a8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0de4b94c-5075-4067-87dd-51d1642680d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0de4b94c-5075-4067-87dd-51d1642680d4
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0de4b94c-5075-4067-87dd-51d1642680d4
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-9df77a48-2e82-493a-92e7-32d0d8b4de81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9df77a48-2e82-493a-92e7-32d0d8b4de81
Content-Type: application/json

--- request body ---
{"handle":"qa-4ea1574b569b","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9df77a48-2e82-493a-92e7-32d0d8b4de81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9df77a48-2e82-493a-92e7-32d0d8b4de81"}
```
