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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-6e24ddbd-22f2-4afb-ab58-dc52d27fa1e9` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-a54b4ed8-3459-4445-83e2-314e5beb9ede` |
| 3 | `GET /v1/conversations/{id}` | 404 | 7 | `qa-ca838fce-769e-4faa-a7ea-dcc1d1a5b45c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-61b283b4-0e50-40b9-84e9-eb7ca3df1556` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-c9dde896-da1b-4694-8f4a-dea3ec2e572d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6e24ddbd-22f2-4afb-ab58-dc52d27fa1e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e24ddbd-22f2-4afb-ab58-dc52d27fa1e9
Content-Type: application/json

--- request body ---
{"handle":"qa-cd429866c7b7","displayName":"QA cd429866c7b7","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e24ddbd-22f2-4afb-ab58-dc52d27fa1e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-cd429866c7b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b128e14-4d67-4a22-823f-3efb83503f17","handle":"qa-cd429866c7b7","displayName":"QA cd429866c7b7","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.173024633Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a54b4ed8-3459-4445-83e2-314e5beb9ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54b4ed8-3459-4445-83e2-314e5beb9ede
Content-Type: application/json

--- request body ---
{"handle":"qa-cd429866c7b7","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a54b4ed8-3459-4445-83e2-314e5beb9ede
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b128e14-4d67-4a22-823f-3efb83503f17"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-ca838fce-769e-4faa-a7ea-dcc1d1a5b45c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca838fce-769e-4faa-a7ea-dcc1d1a5b45c
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca838fce-769e-4faa-a7ea-dcc1d1a5b45c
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-ca838fce-769e-4faa-a7ea-dcc1d1a5b45c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61b283b4-0e50-40b9-84e9-eb7ca3df1556

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b283b4-0e50-40b9-84e9-eb7ca3df1556
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61b283b4-0e50-40b9-84e9-eb7ca3df1556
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
correlation: qa-c9dde896-da1b-4694-8f4a-dea3ec2e572d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9dde896-da1b-4694-8f4a-dea3ec2e572d
Content-Type: application/json

--- request body ---
{"handle":"qa-cd429866c7b7","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9dde896-da1b-4694-8f4a-dea3ec2e572d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c9dde896-da1b-4694-8f4a-dea3ec2e572d"}
```
