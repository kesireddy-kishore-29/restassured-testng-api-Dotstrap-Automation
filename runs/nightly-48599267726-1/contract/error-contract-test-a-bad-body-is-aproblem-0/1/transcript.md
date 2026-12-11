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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-33a9dbb9-0c19-4393-ab14-c57ace88fdd2` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-17679f64-b1e0-4cd9-819d-bf7cce37c911` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-d95fe4e5-fbb0-4c70-bde6-24406669c63b` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-ebfd889e-9827-41d0-89b0-ebd965d460e0` |
| 5 | `POST /v1/auth/token` | 400 | 44 | `qa-3a8c096c-1dfd-4953-958a-d46d20c73197` |
| 6 | `POST /v1/auth/token` | 200 | 87 | `qa-02e447c2-967b-4e22-a7d7-de51a6d722bb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 70 | `qa-ccf158f5-3926-4ac5-ab7e-489770171a47` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-638b73a8-86b9-4085-8b0b-cd63dd3f385e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-b27dade9-30a4-46b2-a1f0-a9a5391cbbf9` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-963b26c2-e90c-43fd-96e5-ad220efa48bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-33a9dbb9-0c19-4393-ab14-c57ace88fdd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33a9dbb9-0c19-4393-ab14-c57ace88fdd2
Content-Type: application/json

--- request body ---
{"handle":"qa-0a968ad9bac6","displayName":"QA 0a968ad9bac6","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-33a9dbb9-0c19-4393-ab14-c57ace88fdd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-0a968ad9bac6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ccb065b-1115-4884-87ce-4889cb168952","handle":"qa-0a968ad9bac6","displayName":"QA 0a968ad9bac6","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.627403589Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17679f64-b1e0-4cd9-819d-bf7cce37c911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17679f64-b1e0-4cd9-819d-bf7cce37c911
Content-Type: application/json

--- request body ---
{"handle":"qa-b8eca5ac8757","displayName":"QA b8eca5ac8757","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-17679f64-b1e0-4cd9-819d-bf7cce37c911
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
Location: /v1/accounts/qa-b8eca5ac8757
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2cc14f45-31d4-4580-8a65-a71592e7e18a","handle":"qa-b8eca5ac8757","displayName":"QA b8eca5ac8757","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.733775586Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d95fe4e5-fbb0-4c70-bde6-24406669c63b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d95fe4e5-fbb0-4c70-bde6-24406669c63b
Content-Type: application/json

--- request body ---
{"handle":"qa-0a968ad9bac6","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d95fe4e5-fbb0-4c70-bde6-24406669c63b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ccb065b-1115-4884-87ce-4889cb168952"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ebfd889e-9827-41d0-89b0-ebd965d460e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebfd889e-9827-41d0-89b0-ebd965d460e0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b8eca5ac8757","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebfd889e-9827-41d0-89b0-ebd965d460e0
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
Location: /v1/conversations/cnv_ad481d09-ba27-4de0-ae91-8c4450cb49fe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ad481d09-ba27-4de0-ae91-8c4450cb49fe","subject":"Error contract","status":"open","region":"eu","participants":["qa-0a968ad9bac6","qa-b8eca5ac8757"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.836931229Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3a8c096c-1dfd-4953-958a-d46d20c73197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a8c096c-1dfd-4953-958a-d46d20c73197
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a8c096c-1dfd-4953-958a-d46d20c73197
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
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-3a8c096c-1dfd-4953-958a-d46d20c73197"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-02e447c2-967b-4e22-a7d7-de51a6d722bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02e447c2-967b-4e22-a7d7-de51a6d722bb
Content-Type: application/json

--- request body ---
{"handle":"qa-b8eca5ac8757","password":"****"}

--- response: 200 in 87 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-02e447c2-967b-4e22-a7d7-de51a6d722bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2cc14f45-31d4-4580-8a65-a71592e7e18a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccf158f5-3926-4ac5-ab7e-489770171a47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccf158f5-3926-4ac5-ab7e-489770171a47
Content-Type: application/json

--- response: 204 in 70 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccf158f5-3926-4ac5-ab7e-489770171a47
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
correlation: qa-638b73a8-86b9-4085-8b0b-cd63dd3f385e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-638b73a8-86b9-4085-8b0b-cd63dd3f385e
Content-Type: application/json

--- request body ---
{"handle":"qa-b8eca5ac8757","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-638b73a8-86b9-4085-8b0b-cd63dd3f385e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-638b73a8-86b9-4085-8b0b-cd63dd3f385e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b27dade9-30a4-46b2-a1f0-a9a5391cbbf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b27dade9-30a4-46b2-a1f0-a9a5391cbbf9
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b27dade9-30a4-46b2-a1f0-a9a5391cbbf9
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
correlation: qa-963b26c2-e90c-43fd-96e5-ad220efa48bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-963b26c2-e90c-43fd-96e5-ad220efa48bb
Content-Type: application/json

--- request body ---
{"handle":"qa-0a968ad9bac6","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-963b26c2-e90c-43fd-96e5-ad220efa48bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-963b26c2-e90c-43fd-96e5-ad220efa48bb"}
```
