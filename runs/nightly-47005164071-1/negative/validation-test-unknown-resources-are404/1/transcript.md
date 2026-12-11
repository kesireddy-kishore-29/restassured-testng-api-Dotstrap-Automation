# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-d297cc23-1fb9-4dcd-9fe1-84e132bad21b` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-e80d95b4-b214-41c1-93a6-58ecde1626ed` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-647805b8-6682-4451-b818-c053ffe49f75` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 13 | `qa-5a9e3ec2-b60a-48e1-8e64-543c0ec91795` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9fc0cbdf-c3e5-4c4b-80c5-15cbec3720c7` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-ccae298c-64fd-44cc-9a59-ab1501db724e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d297cc23-1fb9-4dcd-9fe1-84e132bad21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d297cc23-1fb9-4dcd-9fe1-84e132bad21b
Content-Type: application/json

--- request body ---
{"handle":"qa-f8dd0f91b714","displayName":"QA f8dd0f91b714","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d297cc23-1fb9-4dcd-9fe1-84e132bad21b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-f8dd0f91b714
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b44fecd3-2d39-4776-9beb-9d6d59c20d42","handle":"qa-f8dd0f91b714","displayName":"QA f8dd0f91b714","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.199070800Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e80d95b4-b214-41c1-93a6-58ecde1626ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e80d95b4-b214-41c1-93a6-58ecde1626ed
Content-Type: application/json

--- request body ---
{"handle":"qa-f8dd0f91b714","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e80d95b4-b214-41c1-93a6-58ecde1626ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b44fecd3-2d39-4776-9beb-9d6d59c20d42"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-647805b8-6682-4451-b818-c053ffe49f75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-647805b8-6682-4451-b818-c053ffe49f75
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-647805b8-6682-4451-b818-c053ffe49f75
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-647805b8-6682-4451-b818-c053ffe49f75"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-5a9e3ec2-b60a-48e1-8e64-543c0ec91795

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a9e3ec2-b60a-48e1-8e64-543c0ec91795
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a9e3ec2-b60a-48e1-8e64-543c0ec91795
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-5a9e3ec2-b60a-48e1-8e64-543c0ec91795"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fc0cbdf-c3e5-4c4b-80c5-15cbec3720c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fc0cbdf-c3e5-4c4b-80c5-15cbec3720c7
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fc0cbdf-c3e5-4c4b-80c5-15cbec3720c7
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ccae298c-64fd-44cc-9a59-ab1501db724e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccae298c-64fd-44cc-9a59-ab1501db724e
Content-Type: application/json

--- request body ---
{"handle":"qa-f8dd0f91b714","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccae298c-64fd-44cc-9a59-ab1501db724e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccae298c-64fd-44cc-9a59-ab1501db724e"}
```
