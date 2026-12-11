# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-fc260821-7c4f-45ee-b488-a754a9cd7ef3` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-abdb5ace-73f7-4ca9-b8ea-0bf48d2cf5ca` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-e9f1dc1e-2dcc-483e-a5aa-f71a43ccaae6` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-dc6335d6-fe82-47f6-a077-5b27e7e376f9` |
| 5 | `GET /v1/conversations` | 503 | 29 | `qa-1fc5e86d-f27f-4413-93e6-d64e0b997271` |
| 6 | `POST /v1/auth/token` | 200 | 78 | `qa-e9c19392-bff6-4950-97de-24b64ab46ff3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-6772c66e-34cb-433e-ba25-793b1e79bc0b` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-3093b380-b7b6-4e00-ba2e-38eec12ca875` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0efb1489-3ff1-41a9-bb4f-ff75baf275a9` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-73509f5a-2b7d-4c6a-ba86-6193c62d84c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc260821-7c4f-45ee-b488-a754a9cd7ef3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc260821-7c4f-45ee-b488-a754a9cd7ef3
Content-Type: application/json

--- request body ---
{"handle":"qa-699dba825cb3","displayName":"QA 699dba825cb3","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc260821-7c4f-45ee-b488-a754a9cd7ef3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Location: /v1/accounts/qa-699dba825cb3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb46138d-f652-4310-b17f-39c44e591c5a","handle":"qa-699dba825cb3","displayName":"QA 699dba825cb3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.445819136Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-abdb5ace-73f7-4ca9-b8ea-0bf48d2cf5ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abdb5ace-73f7-4ca9-b8ea-0bf48d2cf5ca
Content-Type: application/json

--- request body ---
{"handle":"qa-11aebd99386c","displayName":"QA 11aebd99386c","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-abdb5ace-73f7-4ca9-b8ea-0bf48d2cf5ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Location: /v1/accounts/qa-11aebd99386c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f60978a9-5ca1-4c4f-87fe-e0b3577ccb0c","handle":"qa-11aebd99386c","displayName":"QA 11aebd99386c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.510023917Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e9f1dc1e-2dcc-483e-a5aa-f71a43ccaae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9f1dc1e-2dcc-483e-a5aa-f71a43ccaae6
Content-Type: application/json

--- request body ---
{"handle":"qa-699dba825cb3","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9f1dc1e-2dcc-483e-a5aa-f71a43ccaae6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb46138d-f652-4310-b17f-39c44e591c5a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dc6335d6-fe82-47f6-a077-5b27e7e376f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc6335d6-fe82-47f6-a077-5b27e7e376f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-11aebd99386c","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc6335d6-fe82-47f6-a077-5b27e7e376f9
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
Location: /v1/conversations/cnv_bac6f97c-f094-488c-896c-d29aaae693d7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bac6f97c-f094-488c-896c-d29aaae693d7","subject":"Error contract","status":"open","region":"eu","participants":["qa-699dba825cb3","qa-11aebd99386c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.574137756Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-1fc5e86d-f27f-4413-93e6-d64e0b997271

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a74f307e-3c73-4c24-8c13-3f644c611f70
X-Correlation-Id: qa-1fc5e86d-f27f-4413-93e6-d64e0b997271
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fc5e86d-f27f-4413-93e6-d64e0b997271
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-1fc5e86d-f27f-4413-93e6-d64e0b997271"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9c19392-bff6-4950-97de-24b64ab46ff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9c19392-bff6-4950-97de-24b64ab46ff3
Content-Type: application/json

--- request body ---
{"handle":"qa-11aebd99386c","password":"****"}

--- response: 200 in 78 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9c19392-bff6-4950-97de-24b64ab46ff3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f60978a9-5ca1-4c4f-87fe-e0b3577ccb0c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6772c66e-34cb-433e-ba25-793b1e79bc0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6772c66e-34cb-433e-ba25-793b1e79bc0b
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6772c66e-34cb-433e-ba25-793b1e79bc0b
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
correlation: qa-3093b380-b7b6-4e00-ba2e-38eec12ca875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3093b380-b7b6-4e00-ba2e-38eec12ca875
Content-Type: application/json

--- request body ---
{"handle":"qa-11aebd99386c","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3093b380-b7b6-4e00-ba2e-38eec12ca875
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3093b380-b7b6-4e00-ba2e-38eec12ca875"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0efb1489-3ff1-41a9-bb4f-ff75baf275a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0efb1489-3ff1-41a9-bb4f-ff75baf275a9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0efb1489-3ff1-41a9-bb4f-ff75baf275a9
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
correlation: qa-73509f5a-2b7d-4c6a-ba86-6193c62d84c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73509f5a-2b7d-4c6a-ba86-6193c62d84c0
Content-Type: application/json

--- request body ---
{"handle":"qa-699dba825cb3","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73509f5a-2b7d-4c6a-ba86-6193c62d84c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73509f5a-2b7d-4c6a-ba86-6193c62d84c0"}
```
