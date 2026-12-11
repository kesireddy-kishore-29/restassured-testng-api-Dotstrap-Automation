# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-c7776bbb-e8c3-49fb-98ce-5c4373b75354` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-cf9aa36f-1e9b-4db1-9318-6d177c862ad1` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-e41dbdf5-7222-451c-957c-4f76e7987395` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-2a692544-5c81-431b-8e20-6e008d0a207f` |
| 5 | `POST /v1/conversations` | 415 | 8 | `qa-aeea7079-0c5c-40e6-b3e3-19594831daf0` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-e838e4bd-a075-47c3-a535-da322feba776` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-789fd91d-6514-4f72-a3e2-9b0940f7df5f` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-7eb2830d-f4dd-4c9c-bd76-f93f23cea895` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b05899a1-f7ec-4443-9c16-f0fec032393e` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-0e104421-eac6-4835-9e79-f7ac1d4bf04e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7776bbb-e8c3-49fb-98ce-5c4373b75354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7776bbb-e8c3-49fb-98ce-5c4373b75354
Content-Type: application/json

--- request body ---
{"handle":"qa-ce6b127560ca","displayName":"QA ce6b127560ca","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7776bbb-e8c3-49fb-98ce-5c4373b75354
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Location: /v1/accounts/qa-ce6b127560ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e533b76-2ff6-4e04-91e6-506fcb22e04f","handle":"qa-ce6b127560ca","displayName":"QA ce6b127560ca","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.811835294Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf9aa36f-1e9b-4db1-9318-6d177c862ad1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf9aa36f-1e9b-4db1-9318-6d177c862ad1
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4798bd772a","displayName":"QA 1e4798bd772a","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf9aa36f-1e9b-4db1-9318-6d177c862ad1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Location: /v1/accounts/qa-1e4798bd772a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19a792aa-5039-4d93-8f68-486044ed9623","handle":"qa-1e4798bd772a","displayName":"QA 1e4798bd772a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.852467447Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e41dbdf5-7222-451c-957c-4f76e7987395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e41dbdf5-7222-451c-957c-4f76e7987395
Content-Type: application/json

--- request body ---
{"handle":"qa-ce6b127560ca","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e41dbdf5-7222-451c-957c-4f76e7987395
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e533b76-2ff6-4e04-91e6-506fcb22e04f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2a692544-5c81-431b-8e20-6e008d0a207f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a692544-5c81-431b-8e20-6e008d0a207f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e4798bd772a","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a692544-5c81-431b-8e20-6e008d0a207f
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
Location: /v1/conversations/cnv_43c0e4c5-f5b4-44e1-a491-fbcb8abe128e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_43c0e4c5-f5b4-44e1-a491-fbcb8abe128e","subject":"Error contract","status":"open","region":"eu","participants":["qa-ce6b127560ca","qa-1e4798bd772a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.922465114Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-aeea7079-0c5c-40e6-b3e3-19594831daf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeea7079-0c5c-40e6-b3e3-19594831daf0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aeea7079-0c5c-40e6-b3e3-19594831daf0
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-aeea7079-0c5c-40e6-b3e3-19594831daf0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e838e4bd-a075-47c3-a535-da322feba776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e838e4bd-a075-47c3-a535-da322feba776
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4798bd772a","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-e838e4bd-a075-47c3-a535-da322feba776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19a792aa-5039-4d93-8f68-486044ed9623"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-789fd91d-6514-4f72-a3e2-9b0940f7df5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-789fd91d-6514-4f72-a3e2-9b0940f7df5f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-789fd91d-6514-4f72-a3e2-9b0940f7df5f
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
correlation: qa-7eb2830d-f4dd-4c9c-bd76-f93f23cea895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eb2830d-f4dd-4c9c-bd76-f93f23cea895
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4798bd772a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7eb2830d-f4dd-4c9c-bd76-f93f23cea895
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7eb2830d-f4dd-4c9c-bd76-f93f23cea895"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b05899a1-f7ec-4443-9c16-f0fec032393e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b05899a1-f7ec-4443-9c16-f0fec032393e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b05899a1-f7ec-4443-9c16-f0fec032393e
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
correlation: qa-0e104421-eac6-4835-9e79-f7ac1d4bf04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e104421-eac6-4835-9e79-f7ac1d4bf04e
Content-Type: application/json

--- request body ---
{"handle":"qa-ce6b127560ca","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e104421-eac6-4835-9e79-f7ac1d4bf04e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e104421-eac6-4835-9e79-f7ac1d4bf04e"}
```
