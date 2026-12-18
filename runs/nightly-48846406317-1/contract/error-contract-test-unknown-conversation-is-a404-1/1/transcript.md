# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-c8a6db06-9ac9-4663-b80a-4428ae2b9143` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-84d92ebf-65b0-47c9-8124-368b8e77819d` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 17 | `qa-7febd13a-7a69-48bd-b2e5-fc605774e4cd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-e6676946-a30c-4eb6-9af1-4ebf27e9520d` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-38cc4a4a-dac4-4866-a05f-586ce95c4021` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8a6db06-9ac9-4663-b80a-4428ae2b9143

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a6db06-9ac9-4663-b80a-4428ae2b9143
Content-Type: application/json

--- request body ---
{"handle":"qa-61933e95578c","displayName":"QA 61933e95578c","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8a6db06-9ac9-4663-b80a-4428ae2b9143
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 5
Location: /v1/accounts/qa-61933e95578c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2157b8f7-3827-4c09-bfa4-8c3b1b0fbd64","handle":"qa-61933e95578c","displayName":"QA 61933e95578c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.563886510Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-84d92ebf-65b0-47c9-8124-368b8e77819d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84d92ebf-65b0-47c9-8124-368b8e77819d
Content-Type: application/json

--- request body ---
{"handle":"qa-61933e95578c","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-84d92ebf-65b0-47c9-8124-368b8e77819d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2157b8f7-3827-4c09-bfa4-8c3b1b0fbd64"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-7febd13a-7a69-48bd-b2e5-fc605774e4cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7febd13a-7a69-48bd-b2e5-fc605774e4cd
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7febd13a-7a69-48bd-b2e5-fc605774e4cd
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-7febd13a-7a69-48bd-b2e5-fc605774e4cd"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e6676946-a30c-4eb6-9af1-4ebf27e9520d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6676946-a30c-4eb6-9af1-4ebf27e9520d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e6676946-a30c-4eb6-9af1-4ebf27e9520d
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
correlation: qa-38cc4a4a-dac4-4866-a05f-586ce95c4021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38cc4a4a-dac4-4866-a05f-586ce95c4021
Content-Type: application/json

--- request body ---
{"handle":"qa-61933e95578c","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38cc4a4a-dac4-4866-a05f-586ce95c4021
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38cc4a4a-dac4-4866-a05f-586ce95c4021"}
```
