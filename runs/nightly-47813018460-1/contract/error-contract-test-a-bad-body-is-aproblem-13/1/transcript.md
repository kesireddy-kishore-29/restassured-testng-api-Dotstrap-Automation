# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-91dfa1a2-2970-4bfb-b661-be075b3b98ce` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-9cbf2c16-ab21-421b-bff3-ac0bd7452157` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-149fdf1c-5a01-4471-a071-cece4c723286` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-b7cc07bb-0ab8-4902-bfe4-481da0c4ce2a` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 55 | `qa-778c3173-15e0-4a22-8667-22c06275aa7c` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-c53e6964-f463-46c3-a48c-3de7af31b84b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f7e1c168-9e3a-4d03-967a-95e2169b4e3f` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-2f0776af-1858-42fd-ac52-0749eddb0425` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-4e196d31-5902-4235-baef-eb37871f201e` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-42047438-b44b-401c-8960-aa571b18d8b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-91dfa1a2-2970-4bfb-b661-be075b3b98ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91dfa1a2-2970-4bfb-b661-be075b3b98ce
Content-Type: application/json

--- request body ---
{"handle":"qa-9742b2d88779","displayName":"QA 9742b2d88779","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-91dfa1a2-2970-4bfb-b661-be075b3b98ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Location: /v1/accounts/qa-9742b2d88779
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a633d59-2421-4415-a5fa-223d3ace0a68","handle":"qa-9742b2d88779","displayName":"QA 9742b2d88779","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.243352247Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9cbf2c16-ab21-421b-bff3-ac0bd7452157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cbf2c16-ab21-421b-bff3-ac0bd7452157
Content-Type: application/json

--- request body ---
{"handle":"qa-59bfa1eb9035","displayName":"QA 59bfa1eb9035","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cbf2c16-ab21-421b-bff3-ac0bd7452157
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Location: /v1/accounts/qa-59bfa1eb9035
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d33ba788-0471-42b6-9272-fbd622511071","handle":"qa-59bfa1eb9035","displayName":"QA 59bfa1eb9035","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.291537305Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-149fdf1c-5a01-4471-a071-cece4c723286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-149fdf1c-5a01-4471-a071-cece4c723286
Content-Type: application/json

--- request body ---
{"handle":"qa-9742b2d88779","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-149fdf1c-5a01-4471-a071-cece4c723286
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a633d59-2421-4415-a5fa-223d3ace0a68"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b7cc07bb-0ab8-4902-bfe4-481da0c4ce2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7cc07bb-0ab8-4902-bfe4-481da0c4ce2a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59bfa1eb9035","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7cc07bb-0ab8-4902-bfe4-481da0c4ce2a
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
Location: /v1/conversations/cnv_415567b4-2129-4279-8434-c7c683847d3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_415567b4-2129-4279-8434-c7c683847d3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-9742b2d88779","qa-59bfa1eb9035"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.421228986Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_415567b4-2129-4279-8434-c7c683847d3a/messages
correlation: qa-778c3173-15e0-4a22-8667-22c06275aa7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-778c3173-15e0-4a22-8667-22c06275aa7c
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-778c3173-15e0-4a22-8667-22c06275aa7c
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_415567b4-2129-4279-8434-c7c683847d3a/messages","correlationId":"qa-778c3173-15e0-4a22-8667-22c06275aa7c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c53e6964-f463-46c3-a48c-3de7af31b84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c53e6964-f463-46c3-a48c-3de7af31b84b
Content-Type: application/json

--- request body ---
{"handle":"qa-59bfa1eb9035","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c53e6964-f463-46c3-a48c-3de7af31b84b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d33ba788-0471-42b6-9272-fbd622511071"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7e1c168-9e3a-4d03-967a-95e2169b4e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e1c168-9e3a-4d03-967a-95e2169b4e3f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7e1c168-9e3a-4d03-967a-95e2169b4e3f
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
correlation: qa-2f0776af-1858-42fd-ac52-0749eddb0425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f0776af-1858-42fd-ac52-0749eddb0425
Content-Type: application/json

--- request body ---
{"handle":"qa-59bfa1eb9035","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f0776af-1858-42fd-ac52-0749eddb0425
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f0776af-1858-42fd-ac52-0749eddb0425"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e196d31-5902-4235-baef-eb37871f201e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e196d31-5902-4235-baef-eb37871f201e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e196d31-5902-4235-baef-eb37871f201e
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
correlation: qa-42047438-b44b-401c-8960-aa571b18d8b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42047438-b44b-401c-8960-aa571b18d8b9
Content-Type: application/json

--- request body ---
{"handle":"qa-9742b2d88779","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42047438-b44b-401c-8960-aa571b18d8b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42047438-b44b-401c-8960-aa571b18d8b9"}
```
