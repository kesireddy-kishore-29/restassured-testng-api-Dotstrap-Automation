# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 477 | `qa-672318c5-6f62-4938-8721-3c224d1a3e5c` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-9755842a-0018-45e4-99fa-7f3ac6da1990` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-a42773dd-e096-4897-9dbe-da14cbf003d3` |
| 4 | `POST /v1/conversations` | 201 | 80 | `qa-8503ba55-03dc-4ca6-88b8-d3587111ce09` |
| 5 | `POST /v1/accounts` | 503 | 14 | `qa-017a16d3-b1e7-49b8-80f1-db6838c74370` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-68224b95-c692-41d6-b504-6a7b49230175` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-ac991373-2cc0-4b2c-92cb-f63065f83794` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-dc1f2e1d-efc6-4dca-b334-577bf61de3b4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-ab972b87-e4ae-4cfe-ba06-a232206334a9` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-5bc4e783-e78a-4e5c-9f1f-81eb913e0d78` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-672318c5-6f62-4938-8721-3c224d1a3e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-672318c5-6f62-4938-8721-3c224d1a3e5c
Content-Type: application/json

--- request body ---
{"handle":"qa-0362b960cc4e","displayName":"QA 0362b960cc4e","password":"****","region":"eu"}

--- response: 201 in 477 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-672318c5-6f62-4938-8721-3c224d1a3e5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-0362b960cc4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f679ffe1-cd92-4c3a-929d-9dce98c3080a","handle":"qa-0362b960cc4e","displayName":"QA 0362b960cc4e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.988804026Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9755842a-0018-45e4-99fa-7f3ac6da1990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9755842a-0018-45e4-99fa-7f3ac6da1990
Content-Type: application/json

--- request body ---
{"handle":"qa-2515fb4c031c","displayName":"QA 2515fb4c031c","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9755842a-0018-45e4-99fa-7f3ac6da1990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-2515fb4c031c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c05aa1b1-e20f-4c34-85ea-a8455d25748c","handle":"qa-2515fb4c031c","displayName":"QA 2515fb4c031c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.361213476Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a42773dd-e096-4897-9dbe-da14cbf003d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a42773dd-e096-4897-9dbe-da14cbf003d3
Content-Type: application/json

--- request body ---
{"handle":"qa-0362b960cc4e","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a42773dd-e096-4897-9dbe-da14cbf003d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f679ffe1-cd92-4c3a-929d-9dce98c3080a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8503ba55-03dc-4ca6-88b8-d3587111ce09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8503ba55-03dc-4ca6-88b8-d3587111ce09
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2515fb4c031c","subject":"Error contract","message":"Hi"}

--- response: 201 in 80 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8503ba55-03dc-4ca6-88b8-d3587111ce09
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
Location: /v1/conversations/cnv_872117d5-217e-41e7-a39c-df479f5caa5e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_872117d5-217e-41e7-a39c-df479f5caa5e","subject":"Error contract","status":"open","region":"eu","participants":["qa-0362b960cc4e","qa-2515fb4c031c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.550734895Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-017a16d3-b1e7-49b8-80f1-db6838c74370

--- request headers ---
Accept: application/json
X-Fault-Key: fca0d0d5-8855-44ae-9117-b53e677bbe93
X-Fault: unavailable-once
X-Correlation-Id: qa-017a16d3-b1e7-49b8-80f1-db6838c74370
Content-Type: application/json

--- request body ---
{"handle":"qa-23d0a8ea8925","displayName":"QA 23d0a8ea8925","password":"****","region":"eu"}

--- response: 503 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-017a16d3-b1e7-49b8-80f1-db6838c74370
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-017a16d3-b1e7-49b8-80f1-db6838c74370"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-68224b95-c692-41d6-b504-6a7b49230175

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68224b95-c692-41d6-b504-6a7b49230175
Content-Type: application/json

--- request body ---
{"handle":"qa-2515fb4c031c","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-68224b95-c692-41d6-b504-6a7b49230175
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c05aa1b1-e20f-4c34-85ea-a8455d25748c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac991373-2cc0-4b2c-92cb-f63065f83794

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac991373-2cc0-4b2c-92cb-f63065f83794
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac991373-2cc0-4b2c-92cb-f63065f83794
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
correlation: qa-dc1f2e1d-efc6-4dca-b334-577bf61de3b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc1f2e1d-efc6-4dca-b334-577bf61de3b4
Content-Type: application/json

--- request body ---
{"handle":"qa-2515fb4c031c","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc1f2e1d-efc6-4dca-b334-577bf61de3b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc1f2e1d-efc6-4dca-b334-577bf61de3b4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab972b87-e4ae-4cfe-ba06-a232206334a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab972b87-e4ae-4cfe-ba06-a232206334a9
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab972b87-e4ae-4cfe-ba06-a232206334a9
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
correlation: qa-5bc4e783-e78a-4e5c-9f1f-81eb913e0d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc4e783-e78a-4e5c-9f1f-81eb913e0d78
Content-Type: application/json

--- request body ---
{"handle":"qa-0362b960cc4e","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bc4e783-e78a-4e5c-9f1f-81eb913e0d78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bc4e783-e78a-4e5c-9f1f-81eb913e0d78"}
```
