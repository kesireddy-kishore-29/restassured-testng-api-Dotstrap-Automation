# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-bf2647aa-032c-4923-8264-98180d74b005` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-1772279a-21bd-4af8-ba6b-45fe7808f249` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-6eea79d1-ee41-4050-b0b7-db1089424a5d` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-3c4b4d8e-7118-4664-bfd8-ee3dbfabd3a7` |
| 5 | `PATCH /v1/accounts/me` | 415 | 8 | `qa-22a6734a-b703-4e3a-8fab-bc02a3fd6544` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-08defae2-7fc1-4cf2-bf31-dd0d76796394` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-fa5b0799-83f0-4aeb-b9f5-03ccf866703e` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-e3203fe7-78d7-4e66-964f-694fe0347210` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e950c69b-8132-4048-93b9-5bff13cbf9ef` |
| 10 | `POST /v1/auth/token` | 401 | 51 | `qa-b8663f91-6898-4a3f-a8ea-c254f697f2dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bf2647aa-032c-4923-8264-98180d74b005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf2647aa-032c-4923-8264-98180d74b005
Content-Type: application/json

--- request body ---
{"handle":"qa-4eeda7e32e1a","displayName":"QA 4eeda7e32e1a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf2647aa-032c-4923-8264-98180d74b005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Location: /v1/accounts/qa-4eeda7e32e1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_390d62b5-bbfa-45de-94fb-8b0e8a805b32","handle":"qa-4eeda7e32e1a","displayName":"QA 4eeda7e32e1a","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.525347968Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1772279a-21bd-4af8-ba6b-45fe7808f249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1772279a-21bd-4af8-ba6b-45fe7808f249
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fb7dbc1dbf","displayName":"QA d2fb7dbc1dbf","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1772279a-21bd-4af8-ba6b-45fe7808f249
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
Location: /v1/accounts/qa-d2fb7dbc1dbf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_009d5550-7392-4e8e-868e-c94555bdcb0f","handle":"qa-d2fb7dbc1dbf","displayName":"QA d2fb7dbc1dbf","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.558534601Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6eea79d1-ee41-4050-b0b7-db1089424a5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6eea79d1-ee41-4050-b0b7-db1089424a5d
Content-Type: application/json

--- request body ---
{"handle":"qa-4eeda7e32e1a","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6eea79d1-ee41-4050-b0b7-db1089424a5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_390d62b5-bbfa-45de-94fb-8b0e8a805b32"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c4b4d8e-7118-4664-bfd8-ee3dbfabd3a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c4b4d8e-7118-4664-bfd8-ee3dbfabd3a7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d2fb7dbc1dbf","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c4b4d8e-7118-4664-bfd8-ee3dbfabd3a7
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
Location: /v1/conversations/cnv_9193e9ef-4633-4c80-acc2-7dd66b60060e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9193e9ef-4633-4c80-acc2-7dd66b60060e","subject":"Error contract","status":"open","region":"eu","participants":["qa-4eeda7e32e1a","qa-d2fb7dbc1dbf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.646384216Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-22a6734a-b703-4e3a-8fab-bc02a3fd6544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a6734a-b703-4e3a-8fab-bc02a3fd6544
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22a6734a-b703-4e3a-8fab-bc02a3fd6544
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-22a6734a-b703-4e3a-8fab-bc02a3fd6544"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-08defae2-7fc1-4cf2-bf31-dd0d76796394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08defae2-7fc1-4cf2-bf31-dd0d76796394
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fb7dbc1dbf","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-08defae2-7fc1-4cf2-bf31-dd0d76796394
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_009d5550-7392-4e8e-868e-c94555bdcb0f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa5b0799-83f0-4aeb-b9f5-03ccf866703e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa5b0799-83f0-4aeb-b9f5-03ccf866703e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa5b0799-83f0-4aeb-b9f5-03ccf866703e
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
correlation: qa-e3203fe7-78d7-4e66-964f-694fe0347210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3203fe7-78d7-4e66-964f-694fe0347210
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fb7dbc1dbf","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3203fe7-78d7-4e66-964f-694fe0347210
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3203fe7-78d7-4e66-964f-694fe0347210"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e950c69b-8132-4048-93b9-5bff13cbf9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e950c69b-8132-4048-93b9-5bff13cbf9ef
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e950c69b-8132-4048-93b9-5bff13cbf9ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b8663f91-6898-4a3f-a8ea-c254f697f2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8663f91-6898-4a3f-a8ea-c254f697f2dc
Content-Type: application/json

--- request body ---
{"handle":"qa-4eeda7e32e1a","password":"****"}

--- response: 401 in 51 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8663f91-6898-4a3f-a8ea-c254f697f2dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8663f91-6898-4a3f-a8ea-c254f697f2dc"}
```
