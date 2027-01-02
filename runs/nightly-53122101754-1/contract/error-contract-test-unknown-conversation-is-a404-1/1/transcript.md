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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-ef1a9012-838c-4a85-987e-d404a4389967` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-c72a9eb4-ef3f-4d3b-87d3-af25c166abc6` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 7 | `qa-e5d42e72-8b40-4af8-a08f-071e33bbdab4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-2d04612b-45c1-407f-8603-8e52a792ce5a` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-5ad6d651-2e89-4a17-89f5-e8241fbdc02d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef1a9012-838c-4a85-987e-d404a4389967

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef1a9012-838c-4a85-987e-d404a4389967
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0c32666619","displayName":"QA 6e0c32666619","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef1a9012-838c-4a85-987e-d404a4389967
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Location: /v1/accounts/qa-6e0c32666619
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7def348d-0700-4221-ab3f-305f25c7c252","handle":"qa-6e0c32666619","displayName":"QA 6e0c32666619","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.034743463Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c72a9eb4-ef3f-4d3b-87d3-af25c166abc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c72a9eb4-ef3f-4d3b-87d3-af25c166abc6
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0c32666619","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c72a9eb4-ef3f-4d3b-87d3-af25c166abc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7def348d-0700-4221-ab3f-305f25c7c252"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-e5d42e72-8b40-4af8-a08f-071e33bbdab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5d42e72-8b40-4af8-a08f-071e33bbdab4
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5d42e72-8b40-4af8-a08f-071e33bbdab4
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-e5d42e72-8b40-4af8-a08f-071e33bbdab4"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d04612b-45c1-407f-8603-8e52a792ce5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d04612b-45c1-407f-8603-8e52a792ce5a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d04612b-45c1-407f-8603-8e52a792ce5a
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
correlation: qa-5ad6d651-2e89-4a17-89f5-e8241fbdc02d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad6d651-2e89-4a17-89f5-e8241fbdc02d
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0c32666619","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ad6d651-2e89-4a17-89f5-e8241fbdc02d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5ad6d651-2e89-4a17-89f5-e8241fbdc02d"}
```
