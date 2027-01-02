# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 321 | `qa-378f1827-64a6-4514-98dc-37658cbd558c` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-8e5232e4-e8de-47aa-8ee9-5681833df5e5` |
| 3 | `PATCH /v1/accounts/me` | 200 | 48 | `qa-851bf2ad-93ef-4b3c-a841-c7d7bdacce5c` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-596d8321-11ce-49fc-b3f8-ee581e595b9d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d3e1a62c-0f28-48b6-9513-4b90958d77d7` |
| 6 | `POST /v1/auth/token` | 401 | 23 | `qa-66ed547d-85be-4c6d-9e68-1e7434c86072` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-378f1827-64a6-4514-98dc-37658cbd558c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-378f1827-64a6-4514-98dc-37658cbd558c
Content-Type: application/json

--- request body ---
{"handle":"qa-fec0ab29a6c1","displayName":"QA fec0ab29a6c1","password":"****","region":"eu"}

--- response: 201 in 321 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-378f1827-64a6-4514-98dc-37658cbd558c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-fec0ab29a6c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4fd0d63c-4e46-4d91-a5ce-7989bb73c8ef","handle":"qa-fec0ab29a6c1","displayName":"QA fec0ab29a6c1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.320196070Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8e5232e4-e8de-47aa-8ee9-5681833df5e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e5232e4-e8de-47aa-8ee9-5681833df5e5
Content-Type: application/json

--- request body ---
{"handle":"qa-fec0ab29a6c1","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e5232e4-e8de-47aa-8ee9-5681833df5e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4fd0d63c-4e46-4d91-a5ce-7989bb73c8ef"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-851bf2ad-93ef-4b3c-a841-c7d7bdacce5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-851bf2ad-93ef-4b3c-a841-c7d7bdacce5c
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 48 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-851bf2ad-93ef-4b3c-a841-c7d7bdacce5c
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
Content-Length: 179

{"id":"acc_4fd0d63c-4e46-4d91-a5ce-7989bb73c8ef","handle":"qa-fec0ab29a6c1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.320196070Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-596d8321-11ce-49fc-b3f8-ee581e595b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-596d8321-11ce-49fc-b3f8-ee581e595b9d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-596d8321-11ce-49fc-b3f8-ee581e595b9d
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
Content-Length: 179

{"id":"acc_4fd0d63c-4e46-4d91-a5ce-7989bb73c8ef","handle":"qa-fec0ab29a6c1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.320196070Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3e1a62c-0f28-48b6-9513-4b90958d77d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e1a62c-0f28-48b6-9513-4b90958d77d7
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3e1a62c-0f28-48b6-9513-4b90958d77d7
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
correlation: qa-66ed547d-85be-4c6d-9e68-1e7434c86072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66ed547d-85be-4c6d-9e68-1e7434c86072
Content-Type: application/json

--- request body ---
{"handle":"qa-fec0ab29a6c1","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66ed547d-85be-4c6d-9e68-1e7434c86072
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66ed547d-85be-4c6d-9e68-1e7434c86072"}
```
