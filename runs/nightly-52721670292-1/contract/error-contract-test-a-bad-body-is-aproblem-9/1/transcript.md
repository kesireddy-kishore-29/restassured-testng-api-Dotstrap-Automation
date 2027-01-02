# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-022c7495-7544-4b9a-8676-15c0be3a26e9` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-f6b89462-d1fb-4d91-acd5-ae2a44f24b98` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-87a9fefd-59cb-40ca-ac00-9f6aebdbf0be` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-b4448ddf-1e3b-4316-b95c-9f6d70d3009d` |
| 5 | `POST /v1/conversations` | 400 | 13 | `qa-28bdcf85-86f9-4d1b-92f7-c8cf0f18fb78` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-4c11ad01-3a6b-45ed-a07a-477c450ca9f5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d69c1538-aba5-41ec-9223-1c635850524e` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-51470c92-141d-4e1b-8f80-78c636a53c6a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-8cd94421-1943-48bb-b876-fdf432e68e82` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-ace019c2-24a1-4b3b-b16c-f3a17390fae4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-022c7495-7544-4b9a-8676-15c0be3a26e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-022c7495-7544-4b9a-8676-15c0be3a26e9
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb347cd01e4","displayName":"QA 2cb347cd01e4","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-022c7495-7544-4b9a-8676-15c0be3a26e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Location: /v1/accounts/qa-2cb347cd01e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b8c2af0-be33-4bed-8db0-6951a4c79ae6","handle":"qa-2cb347cd01e4","displayName":"QA 2cb347cd01e4","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.588639159Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6b89462-d1fb-4d91-acd5-ae2a44f24b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6b89462-d1fb-4d91-acd5-ae2a44f24b98
Content-Type: application/json

--- request body ---
{"handle":"qa-3fd36847cc8e","displayName":"QA 3fd36847cc8e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6b89462-d1fb-4d91-acd5-ae2a44f24b98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-3fd36847cc8e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f81040b6-58d6-4034-a073-9e9502764e8d","handle":"qa-3fd36847cc8e","displayName":"QA 3fd36847cc8e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.616795096Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-87a9fefd-59cb-40ca-ac00-9f6aebdbf0be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a9fefd-59cb-40ca-ac00-9f6aebdbf0be
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb347cd01e4","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-87a9fefd-59cb-40ca-ac00-9f6aebdbf0be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b8c2af0-be33-4bed-8db0-6951a4c79ae6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b4448ddf-1e3b-4316-b95c-9f6d70d3009d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4448ddf-1e3b-4316-b95c-9f6d70d3009d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3fd36847cc8e","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4448ddf-1e3b-4316-b95c-9f6d70d3009d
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
Location: /v1/conversations/cnv_eac11c39-6b56-41f7-9011-bd7ac5044fb9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eac11c39-6b56-41f7-9011-bd7ac5044fb9","subject":"Error contract","status":"open","region":"eu","participants":["qa-2cb347cd01e4","qa-3fd36847cc8e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.684911858Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-28bdcf85-86f9-4d1b-92f7-c8cf0f18fb78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28bdcf85-86f9-4d1b-92f7-c8cf0f18fb78
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28bdcf85-86f9-4d1b-92f7-c8cf0f18fb78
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-28bdcf85-86f9-4d1b-92f7-c8cf0f18fb78"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4c11ad01-3a6b-45ed-a07a-477c450ca9f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c11ad01-3a6b-45ed-a07a-477c450ca9f5
Content-Type: application/json

--- request body ---
{"handle":"qa-3fd36847cc8e","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c11ad01-3a6b-45ed-a07a-477c450ca9f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f81040b6-58d6-4034-a073-9e9502764e8d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d69c1538-aba5-41ec-9223-1c635850524e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d69c1538-aba5-41ec-9223-1c635850524e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d69c1538-aba5-41ec-9223-1c635850524e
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
correlation: qa-51470c92-141d-4e1b-8f80-78c636a53c6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51470c92-141d-4e1b-8f80-78c636a53c6a
Content-Type: application/json

--- request body ---
{"handle":"qa-3fd36847cc8e","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51470c92-141d-4e1b-8f80-78c636a53c6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51470c92-141d-4e1b-8f80-78c636a53c6a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8cd94421-1943-48bb-b876-fdf432e68e82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd94421-1943-48bb-b876-fdf432e68e82
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8cd94421-1943-48bb-b876-fdf432e68e82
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
correlation: qa-ace019c2-24a1-4b3b-b16c-f3a17390fae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ace019c2-24a1-4b3b-b16c-f3a17390fae4
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb347cd01e4","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ace019c2-24a1-4b3b-b16c-f3a17390fae4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ace019c2-24a1-4b3b-b16c-f3a17390fae4"}
```
