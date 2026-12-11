# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-f97652e2-4403-49a4-b0e6-44f8fcb4f57f` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-6becaacc-55cc-49c5-ae53-ed3f708e3407` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-c75bb087-90c3-4ea2-bdaf-d659fd3953ae` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-e65656c4-c4a1-414a-9272-e0768bcc0cd5` |
| 5 | `PATCH /v1/accounts/me` | 422 | 14 | `qa-02d2a180-b440-4f94-ac61-a7cd872d0802` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-568e8787-f873-4027-b79d-9c04a032161c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-3a5178d8-e231-47ca-a655-c3512ef8f7f0` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-f3403aba-df7d-4873-8e2f-7d54b1d15828` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-aa732654-858a-4d8a-b014-968067cb3a1a` |
| 10 | `POST /v1/auth/token` | 401 | 43 | `qa-1ea11cb5-961e-4e92-ab52-e6da5531c871` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f97652e2-4403-49a4-b0e6-44f8fcb4f57f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f97652e2-4403-49a4-b0e6-44f8fcb4f57f
Content-Type: application/json

--- request body ---
{"handle":"qa-9ccc33441ed5","displayName":"QA 9ccc33441ed5","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f97652e2-4403-49a4-b0e6-44f8fcb4f57f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Location: /v1/accounts/qa-9ccc33441ed5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3c0f34e-24bf-4906-8dc9-e536ee8add89","handle":"qa-9ccc33441ed5","displayName":"QA 9ccc33441ed5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.036498589Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6becaacc-55cc-49c5-ae53-ed3f708e3407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6becaacc-55cc-49c5-ae53-ed3f708e3407
Content-Type: application/json

--- request body ---
{"handle":"qa-85dab1c02207","displayName":"QA 85dab1c02207","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6becaacc-55cc-49c5-ae53-ed3f708e3407
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Location: /v1/accounts/qa-85dab1c02207
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b42c58d-dca9-4674-b83c-01fd2cf5b2a8","handle":"qa-85dab1c02207","displayName":"QA 85dab1c02207","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.069938006Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c75bb087-90c3-4ea2-bdaf-d659fd3953ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c75bb087-90c3-4ea2-bdaf-d659fd3953ae
Content-Type: application/json

--- request body ---
{"handle":"qa-9ccc33441ed5","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c75bb087-90c3-4ea2-bdaf-d659fd3953ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3c0f34e-24bf-4906-8dc9-e536ee8add89"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e65656c4-c4a1-414a-9272-e0768bcc0cd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e65656c4-c4a1-414a-9272-e0768bcc0cd5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-85dab1c02207","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e65656c4-c4a1-414a-9272-e0768bcc0cd5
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
Location: /v1/conversations/cnv_6a62a4a8-8a01-4e84-8d4c-3d8834b30740
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6a62a4a8-8a01-4e84-8d4c-3d8834b30740","subject":"Error contract","status":"open","region":"eu","participants":["qa-9ccc33441ed5","qa-85dab1c02207"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.144462166Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-02d2a180-b440-4f94-ac61-a7cd872d0802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02d2a180-b440-4f94-ac61-a7cd872d0802
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02d2a180-b440-4f94-ac61-a7cd872d0802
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-02d2a180-b440-4f94-ac61-a7cd872d0802","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-568e8787-f873-4027-b79d-9c04a032161c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-568e8787-f873-4027-b79d-9c04a032161c
Content-Type: application/json

--- request body ---
{"handle":"qa-85dab1c02207","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-568e8787-f873-4027-b79d-9c04a032161c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b42c58d-dca9-4674-b83c-01fd2cf5b2a8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a5178d8-e231-47ca-a655-c3512ef8f7f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a5178d8-e231-47ca-a655-c3512ef8f7f0
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a5178d8-e231-47ca-a655-c3512ef8f7f0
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
correlation: qa-f3403aba-df7d-4873-8e2f-7d54b1d15828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3403aba-df7d-4873-8e2f-7d54b1d15828
Content-Type: application/json

--- request body ---
{"handle":"qa-85dab1c02207","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3403aba-df7d-4873-8e2f-7d54b1d15828
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3403aba-df7d-4873-8e2f-7d54b1d15828"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa732654-858a-4d8a-b014-968067cb3a1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa732654-858a-4d8a-b014-968067cb3a1a
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa732654-858a-4d8a-b014-968067cb3a1a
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1ea11cb5-961e-4e92-ab52-e6da5531c871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea11cb5-961e-4e92-ab52-e6da5531c871
Content-Type: application/json

--- request body ---
{"handle":"qa-9ccc33441ed5","password":"****"}

--- response: 401 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ea11cb5-961e-4e92-ab52-e6da5531c871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ea11cb5-961e-4e92-ab52-e6da5531c871"}
```
