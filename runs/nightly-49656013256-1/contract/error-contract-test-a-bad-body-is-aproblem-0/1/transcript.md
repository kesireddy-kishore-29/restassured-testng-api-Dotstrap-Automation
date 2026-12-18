# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-5bf070fe-d0ee-4934-9ad3-fb05d2b94e1c` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-d979acbd-9b11-4e8b-9598-5eae621fb9c5` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-73924d62-2847-4527-8368-5636931e02f2` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-b7c7b65c-65ac-4c09-a854-2a92d1daac72` |
| 5 | `POST /v1/auth/token` | 400 | 5 | `qa-9e5fb8b2-98ee-43be-aee7-755785167ff1` |
| 6 | `POST /v1/auth/token` | 200 | 66 | `qa-1abee026-f0ab-4772-ae06-9dfe6f44c34f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-a523c471-5af7-4d65-86a6-38cedc504895` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-d52158b1-33e9-4003-9955-d2c29faefa88` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-75800596-6bb9-4e67-80af-3bce4605ec20` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-d8088ebc-22d0-45f0-a35f-9e65d70c1639` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bf070fe-d0ee-4934-9ad3-fb05d2b94e1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf070fe-d0ee-4934-9ad3-fb05d2b94e1c
Content-Type: application/json

--- request body ---
{"handle":"qa-1f2ad6071f0f","displayName":"QA 1f2ad6071f0f","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bf070fe-d0ee-4934-9ad3-fb05d2b94e1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-1f2ad6071f0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe543c19-89ed-4b42-b4ff-7a67e41c28a3","handle":"qa-1f2ad6071f0f","displayName":"QA 1f2ad6071f0f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.832032266Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d979acbd-9b11-4e8b-9598-5eae621fb9c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d979acbd-9b11-4e8b-9598-5eae621fb9c5
Content-Type: application/json

--- request body ---
{"handle":"qa-691861d9dc6d","displayName":"QA 691861d9dc6d","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-d979acbd-9b11-4e8b-9598-5eae621fb9c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-691861d9dc6d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e107b873-0d1a-4941-92d1-7afec1065494","handle":"qa-691861d9dc6d","displayName":"QA 691861d9dc6d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.901526481Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-73924d62-2847-4527-8368-5636931e02f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73924d62-2847-4527-8368-5636931e02f2
Content-Type: application/json

--- request body ---
{"handle":"qa-1f2ad6071f0f","password":"****"}

--- response: 200 in 53 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-73924d62-2847-4527-8368-5636931e02f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe543c19-89ed-4b42-b4ff-7a67e41c28a3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b7c7b65c-65ac-4c09-a854-2a92d1daac72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7c7b65c-65ac-4c09-a854-2a92d1daac72
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-691861d9dc6d","subject":"Error contract","message":"Hi"}

--- response: 201 in 45 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7c7b65c-65ac-4c09-a854-2a92d1daac72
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
Location: /v1/conversations/cnv_08e42e9c-cd84-4d15-84d0-ed1e047a5e3f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_08e42e9c-cd84-4d15-84d0-ed1e047a5e3f","subject":"Error contract","status":"open","region":"eu","participants":["qa-1f2ad6071f0f","qa-691861d9dc6d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.018399640Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9e5fb8b2-98ee-43be-aee7-755785167ff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e5fb8b2-98ee-43be-aee7-755785167ff1
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e5fb8b2-98ee-43be-aee7-755785167ff1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-9e5fb8b2-98ee-43be-aee7-755785167ff1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1abee026-f0ab-4772-ae06-9dfe6f44c34f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1abee026-f0ab-4772-ae06-9dfe6f44c34f
Content-Type: application/json

--- request body ---
{"handle":"qa-691861d9dc6d","password":"****"}

--- response: 200 in 66 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1abee026-f0ab-4772-ae06-9dfe6f44c34f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e107b873-0d1a-4941-92d1-7afec1065494"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a523c471-5af7-4d65-86a6-38cedc504895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a523c471-5af7-4d65-86a6-38cedc504895
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a523c471-5af7-4d65-86a6-38cedc504895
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
correlation: qa-d52158b1-33e9-4003-9955-d2c29faefa88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d52158b1-33e9-4003-9955-d2c29faefa88
Content-Type: application/json

--- request body ---
{"handle":"qa-691861d9dc6d","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d52158b1-33e9-4003-9955-d2c29faefa88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d52158b1-33e9-4003-9955-d2c29faefa88"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75800596-6bb9-4e67-80af-3bce4605ec20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75800596-6bb9-4e67-80af-3bce4605ec20
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75800596-6bb9-4e67-80af-3bce4605ec20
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
correlation: qa-d8088ebc-22d0-45f0-a35f-9e65d70c1639

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8088ebc-22d0-45f0-a35f-9e65d70c1639
Content-Type: application/json

--- request body ---
{"handle":"qa-1f2ad6071f0f","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8088ebc-22d0-45f0-a35f-9e65d70c1639
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8088ebc-22d0-45f0-a35f-9e65d70c1639"}
```
