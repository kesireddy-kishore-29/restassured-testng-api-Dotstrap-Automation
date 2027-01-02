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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-90b83275-1f33-4022-adbb-78b92df03b9a` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-feec2224-dcd6-4050-b223-2413da0677e1` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-1572407a-4ece-47e9-b3ae-8dceeec20992` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 10 | `qa-b46e02c6-1d72-4ee1-992e-dc676cd7dd99` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-6b06be25-04c6-4cc3-a11d-02d88c84102d` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-d7814640-ceff-4018-a478-50ec3440ffeb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90b83275-1f33-4022-adbb-78b92df03b9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b83275-1f33-4022-adbb-78b92df03b9a
Content-Type: application/json

--- request body ---
{"handle":"qa-a4fa154e391a","displayName":"QA a4fa154e391a","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b83275-1f33-4022-adbb-78b92df03b9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-a4fa154e391a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7626a95c-af1d-4c01-96ec-b931d85430fb","handle":"qa-a4fa154e391a","displayName":"QA a4fa154e391a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.554847089Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-feec2224-dcd6-4050-b223-2413da0677e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feec2224-dcd6-4050-b223-2413da0677e1
Content-Type: application/json

--- request body ---
{"handle":"qa-a4fa154e391a","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-feec2224-dcd6-4050-b223-2413da0677e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7626a95c-af1d-4c01-96ec-b931d85430fb"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-1572407a-4ece-47e9-b3ae-8dceeec20992

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1572407a-4ece-47e9-b3ae-8dceeec20992
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1572407a-4ece-47e9-b3ae-8dceeec20992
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-1572407a-4ece-47e9-b3ae-8dceeec20992"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-b46e02c6-1d72-4ee1-992e-dc676cd7dd99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b46e02c6-1d72-4ee1-992e-dc676cd7dd99
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b46e02c6-1d72-4ee1-992e-dc676cd7dd99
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-b46e02c6-1d72-4ee1-992e-dc676cd7dd99"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b06be25-04c6-4cc3-a11d-02d88c84102d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b06be25-04c6-4cc3-a11d-02d88c84102d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b06be25-04c6-4cc3-a11d-02d88c84102d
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
correlation: qa-d7814640-ceff-4018-a478-50ec3440ffeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7814640-ceff-4018-a478-50ec3440ffeb
Content-Type: application/json

--- request body ---
{"handle":"qa-a4fa154e391a","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7814640-ceff-4018-a478-50ec3440ffeb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7814640-ceff-4018-a478-50ec3440ffeb"}
```
