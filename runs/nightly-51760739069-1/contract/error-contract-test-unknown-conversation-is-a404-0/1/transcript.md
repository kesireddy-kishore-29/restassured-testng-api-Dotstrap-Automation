# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-4b06fe11-a43b-4383-bf99-8f4385d285c7` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-8428deba-75ba-4896-99a4-9ce14edbd5e8` |
| 3 | `GET /v1/conversations/{id}` | 404 | 25 | `qa-75e1a4f1-2dd2-47e6-bb52-320f9eed3b32` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0a93eb18-94e0-4382-96d3-38134de60707` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-ffdcd81f-66e1-492d-ad1b-76aaa9d74fd4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4b06fe11-a43b-4383-bf99-8f4385d285c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b06fe11-a43b-4383-bf99-8f4385d285c7
Content-Type: application/json

--- request body ---
{"handle":"qa-3bf002722a6a","displayName":"QA 3bf002722a6a","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b06fe11-a43b-4383-bf99-8f4385d285c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Location: /v1/accounts/qa-3bf002722a6a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_617a9210-ffbd-49fa-906a-760bca91a9fa","handle":"qa-3bf002722a6a","displayName":"QA 3bf002722a6a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.933475409Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8428deba-75ba-4896-99a4-9ce14edbd5e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8428deba-75ba-4896-99a4-9ce14edbd5e8
Content-Type: application/json

--- request body ---
{"handle":"qa-3bf002722a6a","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8428deba-75ba-4896-99a4-9ce14edbd5e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_617a9210-ffbd-49fa-906a-760bca91a9fa"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-75e1a4f1-2dd2-47e6-bb52-320f9eed3b32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75e1a4f1-2dd2-47e6-bb52-320f9eed3b32
Content-Type: application/json

--- response: 404 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75e1a4f1-2dd2-47e6-bb52-320f9eed3b32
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-75e1a4f1-2dd2-47e6-bb52-320f9eed3b32"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a93eb18-94e0-4382-96d3-38134de60707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a93eb18-94e0-4382-96d3-38134de60707
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a93eb18-94e0-4382-96d3-38134de60707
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ffdcd81f-66e1-492d-ad1b-76aaa9d74fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffdcd81f-66e1-492d-ad1b-76aaa9d74fd4
Content-Type: application/json

--- request body ---
{"handle":"qa-3bf002722a6a","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffdcd81f-66e1-492d-ad1b-76aaa9d74fd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ffdcd81f-66e1-492d-ad1b-76aaa9d74fd4"}
```
