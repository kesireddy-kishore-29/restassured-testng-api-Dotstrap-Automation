# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 530 | `qa-8ca1dcd6-7e80-417a-8bbe-02ee45b2aa52` |
| 2 | `POST /v1/auth/token` | 200 | 83 | `qa-8b8185e8-adab-4128-aaee-d8c55d0045d0` |
| 3 | `GET /v1/accounts/me` | 200 | 68 | `qa-99e528d3-9e37-4a29-a950-b52df27155e1` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-177e86a3-5851-434e-8d8f-43402a1d7687` |
| 5 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-83a8e12b-a2e5-4665-9ae3-09fa722c1b8d` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-14adad4c-3785-40e8-8072-d4c792b8eb76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8ca1dcd6-7e80-417a-8bbe-02ee45b2aa52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca1dcd6-7e80-417a-8bbe-02ee45b2aa52
Content-Type: application/json

--- request body ---
{"handle":"qa-a6afe5422acb","displayName":"QA a6afe5422acb","password":"****","region":"eu"}

--- response: 201 in 530 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ca1dcd6-7e80-417a-8bbe-02ee45b2aa52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-a6afe5422acb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6bed23c-7f1f-47fd-8f6a-3f44c8634283","handle":"qa-a6afe5422acb","displayName":"QA a6afe5422acb","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.678761647Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8b8185e8-adab-4128-aaee-d8c55d0045d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b8185e8-adab-4128-aaee-d8c55d0045d0
Content-Type: application/json

--- request body ---
{"handle":"qa-a6afe5422acb","password":"****"}

--- response: 200 in 83 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b8185e8-adab-4128-aaee-d8c55d0045d0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6bed23c-7f1f-47fd-8f6a-3f44c8634283"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-99e528d3-9e37-4a29-a950-b52df27155e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99e528d3-9e37-4a29-a950-b52df27155e1
Content-Type: application/json

--- response: 200 in 68 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-99e528d3-9e37-4a29-a950-b52df27155e1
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
Content-Length: 181

{"id":"acc_e6bed23c-7f1f-47fd-8f6a-3f44c8634283","handle":"qa-a6afe5422acb","displayName":"QA a6afe5422acb","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.678761647Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-177e86a3-5851-434e-8d8f-43402a1d7687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-177e86a3-5851-434e-8d8f-43402a1d7687
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-177e86a3-5851-434e-8d8f-43402a1d7687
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
Content-Length: 181

{"id":"acc_e6bed23c-7f1f-47fd-8f6a-3f44c8634283","handle":"qa-a6afe5422acb","displayName":"QA a6afe5422acb","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.678761647Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83a8e12b-a2e5-4665-9ae3-09fa722c1b8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83a8e12b-a2e5-4665-9ae3-09fa722c1b8d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83a8e12b-a2e5-4665-9ae3-09fa722c1b8d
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
correlation: qa-14adad4c-3785-40e8-8072-d4c792b8eb76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14adad4c-3785-40e8-8072-d4c792b8eb76
Content-Type: application/json

--- request body ---
{"handle":"qa-a6afe5422acb","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14adad4c-3785-40e8-8072-d4c792b8eb76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14adad4c-3785-40e8-8072-d4c792b8eb76"}
```
