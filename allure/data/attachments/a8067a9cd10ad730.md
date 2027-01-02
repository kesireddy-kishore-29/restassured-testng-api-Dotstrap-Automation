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
| 1 | `POST /v1/accounts` | 201 | 360 | `qa-ecd3d2c0-5d30-414e-a45b-177260fcfc5b` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-25e5ca36-a339-41ec-b972-08168bb00eec` |
| 3 | `PATCH /v1/accounts/me` | 200 | 63 | `qa-bdab1d9c-3881-47ef-a569-353075ad34af` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-04506818-5296-475e-98f2-92c9bf5f9a05` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-39dbb0f1-e46c-4609-8705-9ed29f653930` |
| 6 | `POST /v1/auth/token` | 401 | 29 | `qa-df1be3dc-294f-4e6d-92af-01388d9d93f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ecd3d2c0-5d30-414e-a45b-177260fcfc5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd3d2c0-5d30-414e-a45b-177260fcfc5b
Content-Type: application/json

--- request body ---
{"handle":"qa-74af47db7f94","displayName":"QA 74af47db7f94","password":"****","region":"eu"}

--- response: 201 in 360 ms ---
Date: Sat, 02 Jan 2027 09:19:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecd3d2c0-5d30-414e-a45b-177260fcfc5b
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
Location: /v1/accounts/qa-74af47db7f94
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66630cd6-479e-44f3-9b5e-a98778c6b971","handle":"qa-74af47db7f94","displayName":"QA 74af47db7f94","region":"eu","role":"user","createdAt":"2027-01-02T09:19:30.793546399Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-25e5ca36-a339-41ec-b972-08168bb00eec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e5ca36-a339-41ec-b972-08168bb00eec
Content-Type: application/json

--- request body ---
{"handle":"qa-74af47db7f94","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-25e5ca36-a339-41ec-b972-08168bb00eec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66630cd6-479e-44f3-9b5e-a98778c6b971"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-bdab1d9c-3881-47ef-a569-353075ad34af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdab1d9c-3881-47ef-a569-353075ad34af
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 63 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdab1d9c-3881-47ef-a569-353075ad34af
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

{"id":"acc_66630cd6-479e-44f3-9b5e-a98778c6b971","handle":"qa-74af47db7f94","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2027-01-02T09:19:30.793546399Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-04506818-5296-475e-98f2-92c9bf5f9a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04506818-5296-475e-98f2-92c9bf5f9a05
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-04506818-5296-475e-98f2-92c9bf5f9a05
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

{"id":"acc_66630cd6-479e-44f3-9b5e-a98778c6b971","handle":"qa-74af47db7f94","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2027-01-02T09:19:30.793546399Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39dbb0f1-e46c-4609-8705-9ed29f653930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39dbb0f1-e46c-4609-8705-9ed29f653930
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39dbb0f1-e46c-4609-8705-9ed29f653930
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
correlation: qa-df1be3dc-294f-4e6d-92af-01388d9d93f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df1be3dc-294f-4e6d-92af-01388d9d93f6
Content-Type: application/json

--- request body ---
{"handle":"qa-74af47db7f94","password":"****"}

--- response: 401 in 29 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df1be3dc-294f-4e6d-92af-01388d9d93f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df1be3dc-294f-4e6d-92af-01388d9d93f6"}
```
