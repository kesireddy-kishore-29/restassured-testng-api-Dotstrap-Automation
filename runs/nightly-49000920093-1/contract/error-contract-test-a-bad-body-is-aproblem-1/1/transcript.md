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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-1ec4e6da-b57b-4b8c-a41e-d4b59bc0cfad` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-5f908161-ef19-498c-b33b-5c292791dacb` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-7aeb5a39-28ca-4c28-8ffd-b89f665d0e75` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-2ed43a45-8c97-45ea-aa07-379ed85ae043` |
| 5 | `POST /v1/auth/token` | 415 | 28 | `qa-5ad74b3d-e82e-487a-880a-46d35b164b96` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-ff3c0527-d3ed-4375-95e6-a200cac1a793` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-eb3a5f65-a97a-40d7-8f7e-932a5dce0d58` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-d1bb99a1-1ff7-40fb-9014-a446f7065c62` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-6bcb53c0-df0b-4fe4-bcc0-dac027229df0` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-79aeac84-a876-4d07-9218-bd1ba16cb1b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ec4e6da-b57b-4b8c-a41e-d4b59bc0cfad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec4e6da-b57b-4b8c-a41e-d4b59bc0cfad
Content-Type: application/json

--- request body ---
{"handle":"qa-215c41615eb7","displayName":"QA 215c41615eb7","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ec4e6da-b57b-4b8c-a41e-d4b59bc0cfad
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
Location: /v1/accounts/qa-215c41615eb7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2bde2c6-d18c-4dfa-80ed-b81f8f9b6e10","handle":"qa-215c41615eb7","displayName":"QA 215c41615eb7","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.626885576Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5f908161-ef19-498c-b33b-5c292791dacb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f908161-ef19-498c-b33b-5c292791dacb
Content-Type: application/json

--- request body ---
{"handle":"qa-122e56dfb9a6","displayName":"QA 122e56dfb9a6","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f908161-ef19-498c-b33b-5c292791dacb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-122e56dfb9a6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd278562-e63d-4c89-aaab-c22a378657af","handle":"qa-122e56dfb9a6","displayName":"QA 122e56dfb9a6","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.675781180Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7aeb5a39-28ca-4c28-8ffd-b89f665d0e75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aeb5a39-28ca-4c28-8ffd-b89f665d0e75
Content-Type: application/json

--- request body ---
{"handle":"qa-215c41615eb7","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aeb5a39-28ca-4c28-8ffd-b89f665d0e75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2bde2c6-d18c-4dfa-80ed-b81f8f9b6e10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2ed43a45-8c97-45ea-aa07-379ed85ae043

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ed43a45-8c97-45ea-aa07-379ed85ae043
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-122e56dfb9a6","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ed43a45-8c97-45ea-aa07-379ed85ae043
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
Location: /v1/conversations/cnv_95fd2dc9-38ae-4437-86b9-c37c8f03d0db
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95fd2dc9-38ae-4437-86b9-c37c8f03d0db","subject":"Error contract","status":"open","region":"eu","participants":["qa-215c41615eb7","qa-122e56dfb9a6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.777543099Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-5ad74b3d-e82e-487a-880a-46d35b164b96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad74b3d-e82e-487a-880a-46d35b164b96
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ad74b3d-e82e-487a-880a-46d35b164b96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-5ad74b3d-e82e-487a-880a-46d35b164b96"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff3c0527-d3ed-4375-95e6-a200cac1a793

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff3c0527-d3ed-4375-95e6-a200cac1a793
Content-Type: application/json

--- request body ---
{"handle":"qa-122e56dfb9a6","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff3c0527-d3ed-4375-95e6-a200cac1a793
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd278562-e63d-4c89-aaab-c22a378657af"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb3a5f65-a97a-40d7-8f7e-932a5dce0d58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb3a5f65-a97a-40d7-8f7e-932a5dce0d58
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb3a5f65-a97a-40d7-8f7e-932a5dce0d58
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
correlation: qa-d1bb99a1-1ff7-40fb-9014-a446f7065c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1bb99a1-1ff7-40fb-9014-a446f7065c62
Content-Type: application/json

--- request body ---
{"handle":"qa-122e56dfb9a6","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1bb99a1-1ff7-40fb-9014-a446f7065c62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1bb99a1-1ff7-40fb-9014-a446f7065c62"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6bcb53c0-df0b-4fe4-bcc0-dac027229df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bcb53c0-df0b-4fe4-bcc0-dac027229df0
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6bcb53c0-df0b-4fe4-bcc0-dac027229df0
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
correlation: qa-79aeac84-a876-4d07-9218-bd1ba16cb1b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79aeac84-a876-4d07-9218-bd1ba16cb1b9
Content-Type: application/json

--- request body ---
{"handle":"qa-215c41615eb7","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79aeac84-a876-4d07-9218-bd1ba16cb1b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-79aeac84-a876-4d07-9218-bd1ba16cb1b9"}
```
