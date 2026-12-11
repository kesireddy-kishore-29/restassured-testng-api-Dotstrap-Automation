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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-60c6cb64-cf77-40f8-b9c8-97a7ddfedfcd` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-d6f6b531-e7b9-4581-bd5a-f2d7262afe27` |
| 3 | `GET /v1/conversations/{id}` | 404 | 16 | `qa-cd29dffc-d7ff-49f3-a504-b89af9dc97fe` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 19 | `qa-8abe3b6a-0674-4912-9d51-8537a1d1d15a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-852696cc-6ffa-4fbf-94d4-e10f925afa41` |
| 6 | `POST /v1/auth/token` | 401 | 18 | `qa-5a4d111f-20ee-4dd3-85af-603f1a2efe6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-60c6cb64-cf77-40f8-b9c8-97a7ddfedfcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60c6cb64-cf77-40f8-b9c8-97a7ddfedfcd
Content-Type: application/json

--- request body ---
{"handle":"qa-be2c8bec0531","displayName":"QA be2c8bec0531","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-60c6cb64-cf77-40f8-b9c8-97a7ddfedfcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-be2c8bec0531
X-Served-Region: eu
Content-Length: 181

{"id":"acc_49fd8d5d-8b8f-4b49-8ac9-c2f2eb94e370","handle":"qa-be2c8bec0531","displayName":"QA be2c8bec0531","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.735039969Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d6f6b531-e7b9-4581-bd5a-f2d7262afe27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f6b531-e7b9-4581-bd5a-f2d7262afe27
Content-Type: application/json

--- request body ---
{"handle":"qa-be2c8bec0531","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6f6b531-e7b9-4581-bd5a-f2d7262afe27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_49fd8d5d-8b8f-4b49-8ac9-c2f2eb94e370"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-cd29dffc-d7ff-49f3-a504-b89af9dc97fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd29dffc-d7ff-49f3-a504-b89af9dc97fe
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd29dffc-d7ff-49f3-a504-b89af9dc97fe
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-cd29dffc-d7ff-49f3-a504-b89af9dc97fe"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-8abe3b6a-0674-4912-9d51-8537a1d1d15a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8abe3b6a-0674-4912-9d51-8537a1d1d15a
Content-Type: application/json

--- response: 404 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8abe3b6a-0674-4912-9d51-8537a1d1d15a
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-8abe3b6a-0674-4912-9d51-8537a1d1d15a"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-852696cc-6ffa-4fbf-94d4-e10f925afa41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-852696cc-6ffa-4fbf-94d4-e10f925afa41
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-852696cc-6ffa-4fbf-94d4-e10f925afa41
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
correlation: qa-5a4d111f-20ee-4dd3-85af-603f1a2efe6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a4d111f-20ee-4dd3-85af-603f1a2efe6b
Content-Type: application/json

--- request body ---
{"handle":"qa-be2c8bec0531","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a4d111f-20ee-4dd3-85af-603f1a2efe6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a4d111f-20ee-4dd3-85af-603f1a2efe6b"}
```
