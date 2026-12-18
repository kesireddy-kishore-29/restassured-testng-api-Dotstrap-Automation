# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-a44d6893-5549-4cff-9451-b7f2227582a8` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-a253be26-95bd-450c-9c9d-76cd4b9cc4cc` |
| 3 | `POST /v1/accounts` | 201 | 43 | `qa-6703cb2a-65d7-4c34-9f71-59f66081384a` |
| 4 | `POST /v1/auth/token` | 200 | 65 | `qa-15812b96-95e2-4a88-a8c9-03198f58377f` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-81268ca0-7baa-4388-99a1-170cd5fb5f62` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-782051f6-1ce4-40b0-bfc4-4161e0c99822` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 33 | `qa-026d8676-8ee5-437d-ab06-baf49f9dae8f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-054e5baf-22b4-4a2f-ab01-1df73345f99b` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-7959c93e-1c31-46fa-921c-b75e506663bb` |
| 10 | `POST /v1/auth/token` | 200 | 53 | `qa-7fab5ede-7928-434a-9952-b0f46ccbf4a0` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-950015f7-2ae0-45b2-b929-11c4b0593136` |
| 12 | `POST /v1/auth/token` | 401 | 25 | `qa-192a2c7e-8fc4-4d27-a398-ada59074d820` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a5a2e0f9-a6e1-49bc-8429-ce89e05b2993` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-9c80ca0e-aaf4-44f7-a56e-98b22174c21b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a44d6893-5549-4cff-9451-b7f2227582a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a44d6893-5549-4cff-9451-b7f2227582a8
Content-Type: application/json

--- request body ---
{"handle":"qa-93fbca340f9d","displayName":"QA 93fbca340f9d","password":"****","region":"eu"}

--- response: 201 in 405 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a44d6893-5549-4cff-9451-b7f2227582a8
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
Location: /v1/accounts/qa-93fbca340f9d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1467b24-b0e9-4d8d-aff2-5b28b53bd0f5","handle":"qa-93fbca340f9d","displayName":"QA 93fbca340f9d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:16.938288299Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a253be26-95bd-450c-9c9d-76cd4b9cc4cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a253be26-95bd-450c-9c9d-76cd4b9cc4cc
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f38be09426","displayName":"QA e3f38be09426","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a253be26-95bd-450c-9c9d-76cd4b9cc4cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-e3f38be09426
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f7899e8-14d3-4a09-89bc-1a9a08bc694c","handle":"qa-e3f38be09426","displayName":"QA e3f38be09426","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.337463399Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6703cb2a-65d7-4c34-9f71-59f66081384a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6703cb2a-65d7-4c34-9f71-59f66081384a
Content-Type: application/json

--- request body ---
{"handle":"qa-e04c09d8502e","displayName":"QA e04c09d8502e","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6703cb2a-65d7-4c34-9f71-59f66081384a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-e04c09d8502e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d0be3b9-1daa-4087-ab41-e3afe7cbf06b","handle":"qa-e04c09d8502e","displayName":"QA e04c09d8502e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.432302173Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-15812b96-95e2-4a88-a8c9-03198f58377f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15812b96-95e2-4a88-a8c9-03198f58377f
Content-Type: application/json

--- request body ---
{"handle":"qa-93fbca340f9d","password":"****"}

--- response: 200 in 65 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-15812b96-95e2-4a88-a8c9-03198f58377f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1467b24-b0e9-4d8d-aff2-5b28b53bd0f5"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-81268ca0-7baa-4388-99a1-170cd5fb5f62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81268ca0-7baa-4388-99a1-170cd5fb5f62
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3f38be09426","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-81268ca0-7baa-4388-99a1-170cd5fb5f62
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
Location: /v1/conversations/cnv_60e072a6-4af5-4fdb-b28f-832bfb4f9074
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_60e072a6-4af5-4fdb-b28f-832bfb4f9074","subject":"Error contract","status":"open","region":"eu","participants":["qa-93fbca340f9d","qa-e3f38be09426"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.552426918Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-782051f6-1ce4-40b0-bfc4-4161e0c99822

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782051f6-1ce4-40b0-bfc4-4161e0c99822
Content-Type: application/json

--- request body ---
{"handle":"qa-e04c09d8502e","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-782051f6-1ce4-40b0-bfc4-4161e0c99822
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d0be3b9-1daa-4087-ab41-e3afe7cbf06b"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_60e072a6-4af5-4fdb-b28f-832bfb4f9074/messages
correlation: qa-026d8676-8ee5-437d-ab06-baf49f9dae8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-026d8676-8ee5-437d-ab06-baf49f9dae8f
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-026d8676-8ee5-437d-ab06-baf49f9dae8f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_60e072a6-4af5-4fdb-b28f-832bfb4f9074/messages","correlationId":"qa-026d8676-8ee5-437d-ab06-baf49f9dae8f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-054e5baf-22b4-4a2f-ab01-1df73345f99b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-054e5baf-22b4-4a2f-ab01-1df73345f99b
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-054e5baf-22b4-4a2f-ab01-1df73345f99b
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
correlation: qa-7959c93e-1c31-46fa-921c-b75e506663bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7959c93e-1c31-46fa-921c-b75e506663bb
Content-Type: application/json

--- request body ---
{"handle":"qa-e04c09d8502e","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7959c93e-1c31-46fa-921c-b75e506663bb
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7959c93e-1c31-46fa-921c-b75e506663bb"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7fab5ede-7928-434a-9952-b0f46ccbf4a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fab5ede-7928-434a-9952-b0f46ccbf4a0
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f38be09426","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fab5ede-7928-434a-9952-b0f46ccbf4a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f7899e8-14d3-4a09-89bc-1a9a08bc694c"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-950015f7-2ae0-45b2-b929-11c4b0593136

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950015f7-2ae0-45b2-b929-11c4b0593136
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-950015f7-2ae0-45b2-b929-11c4b0593136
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
correlation: qa-192a2c7e-8fc4-4d27-a398-ada59074d820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-192a2c7e-8fc4-4d27-a398-ada59074d820
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f38be09426","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-192a2c7e-8fc4-4d27-a398-ada59074d820
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-192a2c7e-8fc4-4d27-a398-ada59074d820"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5a2e0f9-a6e1-49bc-8429-ce89e05b2993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5a2e0f9-a6e1-49bc-8429-ce89e05b2993
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5a2e0f9-a6e1-49bc-8429-ce89e05b2993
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-9c80ca0e-aaf4-44f7-a56e-98b22174c21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c80ca0e-aaf4-44f7-a56e-98b22174c21b
Content-Type: application/json

--- request body ---
{"handle":"qa-93fbca340f9d","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c80ca0e-aaf4-44f7-a56e-98b22174c21b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c80ca0e-aaf4-44f7-a56e-98b22174c21b"}
```
