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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-888726fa-5aa2-495c-900e-6f2814cc4a39` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-6a7ed746-43cf-4166-a285-72320e2d2d38` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 5 | `qa-d6db3a6d-2c35-4da3-942a-ed6f00d8f103` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1c893c62-f373-45e2-94a0-914639ff220b` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-fda6f004-be32-4acb-aaac-a645306b35df` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-888726fa-5aa2-495c-900e-6f2814cc4a39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-888726fa-5aa2-495c-900e-6f2814cc4a39
Content-Type: application/json

--- request body ---
{"handle":"qa-b6e10309f960","displayName":"QA b6e10309f960","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-888726fa-5aa2-495c-900e-6f2814cc4a39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 8
Location: /v1/accounts/qa-b6e10309f960
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd3dbf62-bbce-4090-8af0-a0b5af10d10e","handle":"qa-b6e10309f960","displayName":"QA b6e10309f960","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.945181211Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6a7ed746-43cf-4166-a285-72320e2d2d38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a7ed746-43cf-4166-a285-72320e2d2d38
Content-Type: application/json

--- request body ---
{"handle":"qa-b6e10309f960","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a7ed746-43cf-4166-a285-72320e2d2d38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd3dbf62-bbce-4090-8af0-a0b5af10d10e"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-d6db3a6d-2c35-4da3-942a-ed6f00d8f103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6db3a6d-2c35-4da3-942a-ed6f00d8f103
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6db3a6d-2c35-4da3-942a-ed6f00d8f103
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-d6db3a6d-2c35-4da3-942a-ed6f00d8f103"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c893c62-f373-45e2-94a0-914639ff220b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c893c62-f373-45e2-94a0-914639ff220b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c893c62-f373-45e2-94a0-914639ff220b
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
correlation: qa-fda6f004-be32-4acb-aaac-a645306b35df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fda6f004-be32-4acb-aaac-a645306b35df
Content-Type: application/json

--- request body ---
{"handle":"qa-b6e10309f960","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fda6f004-be32-4acb-aaac-a645306b35df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fda6f004-be32-4acb-aaac-a645306b35df"}
```
