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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-0833efbf-3922-4896-8ba7-8c272daeff9c` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-4d84b969-0418-404b-8056-4dc8b027543d` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-ee04f7d4-d51a-43b3-a807-48023f45c165` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-4f59283e-1a59-4747-b9fe-69ff9db0441c` |
| 5 | `PATCH /v1/accounts/me` | 422 | 16 | `qa-7f2557de-c00e-4822-bdee-bb41c5672f5a` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-ceedfbb6-c1c0-48b3-a99d-81948fad1fa1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f24fc0e1-2d6b-4f46-a8eb-4a6d1f022dcf` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-b82f957f-f4d9-4ca0-bf4a-385327d64f9a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-3a29d776-e63c-4f18-852f-0cac3e3e3edf` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-91c8737b-e77c-4095-9dba-2662843a1dff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0833efbf-3922-4896-8ba7-8c272daeff9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0833efbf-3922-4896-8ba7-8c272daeff9c
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd6f818e22e","displayName":"QA bdd6f818e22e","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0833efbf-3922-4896-8ba7-8c272daeff9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Location: /v1/accounts/qa-bdd6f818e22e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb3c1dcb-e616-4d56-b0a4-d6b2c6c5741e","handle":"qa-bdd6f818e22e","displayName":"QA bdd6f818e22e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.783038634Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d84b969-0418-404b-8056-4dc8b027543d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d84b969-0418-404b-8056-4dc8b027543d
Content-Type: application/json

--- request body ---
{"handle":"qa-8740111464c4","displayName":"QA 8740111464c4","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d84b969-0418-404b-8056-4dc8b027543d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Location: /v1/accounts/qa-8740111464c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_09f5fe8d-3b74-4cbd-b4f4-8159fccefb8f","handle":"qa-8740111464c4","displayName":"QA 8740111464c4","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.816659335Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ee04f7d4-d51a-43b3-a807-48023f45c165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee04f7d4-d51a-43b3-a807-48023f45c165
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd6f818e22e","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee04f7d4-d51a-43b3-a807-48023f45c165
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb3c1dcb-e616-4d56-b0a4-d6b2c6c5741e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4f59283e-1a59-4747-b9fe-69ff9db0441c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f59283e-1a59-4747-b9fe-69ff9db0441c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8740111464c4","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f59283e-1a59-4747-b9fe-69ff9db0441c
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
Location: /v1/conversations/cnv_c1bc93e3-1957-4dd6-bac5-85306f5801a4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c1bc93e3-1957-4dd6-bac5-85306f5801a4","subject":"Error contract","status":"open","region":"eu","participants":["qa-bdd6f818e22e","qa-8740111464c4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.885968932Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7f2557de-c00e-4822-bdee-bb41c5672f5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f2557de-c00e-4822-bdee-bb41c5672f5a
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f2557de-c00e-4822-bdee-bb41c5672f5a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-7f2557de-c00e-4822-bdee-bb41c5672f5a","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ceedfbb6-c1c0-48b3-a99d-81948fad1fa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceedfbb6-c1c0-48b3-a99d-81948fad1fa1
Content-Type: application/json

--- request body ---
{"handle":"qa-8740111464c4","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceedfbb6-c1c0-48b3-a99d-81948fad1fa1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09f5fe8d-3b74-4cbd-b4f4-8159fccefb8f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f24fc0e1-2d6b-4f46-a8eb-4a6d1f022dcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f24fc0e1-2d6b-4f46-a8eb-4a6d1f022dcf
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f24fc0e1-2d6b-4f46-a8eb-4a6d1f022dcf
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
correlation: qa-b82f957f-f4d9-4ca0-bf4a-385327d64f9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b82f957f-f4d9-4ca0-bf4a-385327d64f9a
Content-Type: application/json

--- request body ---
{"handle":"qa-8740111464c4","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b82f957f-f4d9-4ca0-bf4a-385327d64f9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b82f957f-f4d9-4ca0-bf4a-385327d64f9a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a29d776-e63c-4f18-852f-0cac3e3e3edf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a29d776-e63c-4f18-852f-0cac3e3e3edf
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a29d776-e63c-4f18-852f-0cac3e3e3edf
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
correlation: qa-91c8737b-e77c-4095-9dba-2662843a1dff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91c8737b-e77c-4095-9dba-2662843a1dff
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd6f818e22e","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91c8737b-e77c-4095-9dba-2662843a1dff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91c8737b-e77c-4095-9dba-2662843a1dff"}
```
