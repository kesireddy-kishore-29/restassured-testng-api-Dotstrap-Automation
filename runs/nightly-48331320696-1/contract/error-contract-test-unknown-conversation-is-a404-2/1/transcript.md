# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-e31f7f3a-7e42-4ed1-a778-038c9864b48f` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-fb05f499-add0-405e-9663-670a515911b8` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 16 | `qa-196ff64b-8bbf-4f24-9e99-ffebfe1dc2f5` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c406be36-4617-4787-a06f-832ae7c27c57` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-ced2c082-d522-4c4b-8351-752bab616782` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e31f7f3a-7e42-4ed1-a778-038c9864b48f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e31f7f3a-7e42-4ed1-a778-038c9864b48f
Content-Type: application/json

--- request body ---
{"handle":"qa-2b681ac27733","displayName":"QA 2b681ac27733","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e31f7f3a-7e42-4ed1-a778-038c9864b48f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-2b681ac27733
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2c84a0d-e908-41a3-ae1a-a80f297ee88d","handle":"qa-2b681ac27733","displayName":"QA 2b681ac27733","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.726134612Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fb05f499-add0-405e-9663-670a515911b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb05f499-add0-405e-9663-670a515911b8
Content-Type: application/json

--- request body ---
{"handle":"qa-2b681ac27733","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb05f499-add0-405e-9663-670a515911b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2c84a0d-e908-41a3-ae1a-a80f297ee88d"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-196ff64b-8bbf-4f24-9e99-ffebfe1dc2f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-196ff64b-8bbf-4f24-9e99-ffebfe1dc2f5
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-196ff64b-8bbf-4f24-9e99-ffebfe1dc2f5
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-196ff64b-8bbf-4f24-9e99-ffebfe1dc2f5"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c406be36-4617-4787-a06f-832ae7c27c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c406be36-4617-4787-a06f-832ae7c27c57
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c406be36-4617-4787-a06f-832ae7c27c57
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
correlation: qa-ced2c082-d522-4c4b-8351-752bab616782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ced2c082-d522-4c4b-8351-752bab616782
Content-Type: application/json

--- request body ---
{"handle":"qa-2b681ac27733","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ced2c082-d522-4c4b-8351-752bab616782
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ced2c082-d522-4c4b-8351-752bab616782"}
```
