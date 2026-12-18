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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-766eee32-fed4-47b7-aad6-810833f75452` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-c186062a-9dc4-4fe6-8135-9db46abc96bb` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-13230a88-347a-4cb9-90cc-e06f9b5b7307` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-b3fd4e01-ae17-4e5c-9d41-62bdbc282ea5` |
| 5 | `PATCH /v1/accounts/me` | 415 | 11 | `qa-bcffc816-0c6a-4d9f-a6b8-4198678b8f22` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-5df13d43-02ea-4799-88bf-f02e9765fe4a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-cf1e838a-c150-4674-9874-1f02abbe63d7` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-7ebc5165-613a-4f94-90b7-97d670659189` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-f7cd9545-b945-4738-b234-636c08f8c42e` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-9a62c920-589d-4bd9-b580-8c14ec760675` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-766eee32-fed4-47b7-aad6-810833f75452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-766eee32-fed4-47b7-aad6-810833f75452
Content-Type: application/json

--- request body ---
{"handle":"qa-93b206d33353","displayName":"QA 93b206d33353","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-766eee32-fed4-47b7-aad6-810833f75452
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Location: /v1/accounts/qa-93b206d33353
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f053689f-e984-49d0-b137-0d6cdbf25fa9","handle":"qa-93b206d33353","displayName":"QA 93b206d33353","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.651674118Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c186062a-9dc4-4fe6-8135-9db46abc96bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c186062a-9dc4-4fe6-8135-9db46abc96bb
Content-Type: application/json

--- request body ---
{"handle":"qa-33d71bcd57fc","displayName":"QA 33d71bcd57fc","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c186062a-9dc4-4fe6-8135-9db46abc96bb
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
Location: /v1/accounts/qa-33d71bcd57fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d1999b2-573a-4846-a504-871136b7ea1e","handle":"qa-33d71bcd57fc","displayName":"QA 33d71bcd57fc","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.709893373Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-13230a88-347a-4cb9-90cc-e06f9b5b7307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13230a88-347a-4cb9-90cc-e06f9b5b7307
Content-Type: application/json

--- request body ---
{"handle":"qa-93b206d33353","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-13230a88-347a-4cb9-90cc-e06f9b5b7307
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f053689f-e984-49d0-b137-0d6cdbf25fa9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b3fd4e01-ae17-4e5c-9d41-62bdbc282ea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3fd4e01-ae17-4e5c-9d41-62bdbc282ea5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-33d71bcd57fc","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3fd4e01-ae17-4e5c-9d41-62bdbc282ea5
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
Location: /v1/conversations/cnv_6e82f098-29a3-40d7-808c-ccc16edccee7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6e82f098-29a3-40d7-808c-ccc16edccee7","subject":"Error contract","status":"open","region":"eu","participants":["qa-93b206d33353","qa-33d71bcd57fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.810641108Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-bcffc816-0c6a-4d9f-a6b8-4198678b8f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcffc816-0c6a-4d9f-a6b8-4198678b8f22
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcffc816-0c6a-4d9f-a6b8-4198678b8f22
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-bcffc816-0c6a-4d9f-a6b8-4198678b8f22"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5df13d43-02ea-4799-88bf-f02e9765fe4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5df13d43-02ea-4799-88bf-f02e9765fe4a
Content-Type: application/json

--- request body ---
{"handle":"qa-33d71bcd57fc","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5df13d43-02ea-4799-88bf-f02e9765fe4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d1999b2-573a-4846-a504-871136b7ea1e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf1e838a-c150-4674-9874-1f02abbe63d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf1e838a-c150-4674-9874-1f02abbe63d7
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf1e838a-c150-4674-9874-1f02abbe63d7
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
correlation: qa-7ebc5165-613a-4f94-90b7-97d670659189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ebc5165-613a-4f94-90b7-97d670659189
Content-Type: application/json

--- request body ---
{"handle":"qa-33d71bcd57fc","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ebc5165-613a-4f94-90b7-97d670659189
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ebc5165-613a-4f94-90b7-97d670659189"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7cd9545-b945-4738-b234-636c08f8c42e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7cd9545-b945-4738-b234-636c08f8c42e
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7cd9545-b945-4738-b234-636c08f8c42e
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
correlation: qa-9a62c920-589d-4bd9-b580-8c14ec760675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a62c920-589d-4bd9-b580-8c14ec760675
Content-Type: application/json

--- request body ---
{"handle":"qa-93b206d33353","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a62c920-589d-4bd9-b580-8c14ec760675
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9a62c920-589d-4bd9-b580-8c14ec760675"}
```
