# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-3d9e1c39-54a8-427b-a9ea-47a010b1eb7f` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-7498278b-71d4-4437-88d7-32a1ed7a6d2e` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-b8f4e5b1-af03-4636-a917-131533aacfdb` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-0a4e6ca1-731d-475d-a1e9-488f952f37c8` |
| 5 | `PATCH /v1/accounts/me` | 415 | 38 | `qa-b66ad8f3-1f04-4296-b0f2-40da11a357a6` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-692db9bf-3582-4cda-9fc3-0c589ecc7716` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-5a916d92-9d56-4109-bfc3-014e9f69bbb4` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-798c863d-3abd-4e96-a898-54506b2b836b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-27753c49-5b27-4c90-bc8f-166d7dc300f0` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-9d74ee38-6924-44d4-8b85-62f0b45c7a0f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3d9e1c39-54a8-427b-a9ea-47a010b1eb7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9e1c39-54a8-427b-a9ea-47a010b1eb7f
Content-Type: application/json

--- request body ---
{"handle":"qa-e46fc4091196","displayName":"QA e46fc4091196","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9e1c39-54a8-427b-a9ea-47a010b1eb7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Location: /v1/accounts/qa-e46fc4091196
X-Served-Region: eu
Content-Length: 181

{"id":"acc_561cee25-ebef-4b25-bf71-e41c16a2813e","handle":"qa-e46fc4091196","displayName":"QA e46fc4091196","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.470357149Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7498278b-71d4-4437-88d7-32a1ed7a6d2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7498278b-71d4-4437-88d7-32a1ed7a6d2e
Content-Type: application/json

--- request body ---
{"handle":"qa-1e5a7cb7b3f4","displayName":"QA 1e5a7cb7b3f4","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7498278b-71d4-4437-88d7-32a1ed7a6d2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Location: /v1/accounts/qa-1e5a7cb7b3f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_281666d4-7f7d-4e0e-920c-2361d2c1ca6b","handle":"qa-1e5a7cb7b3f4","displayName":"QA 1e5a7cb7b3f4","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.522880456Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b8f4e5b1-af03-4636-a917-131533aacfdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8f4e5b1-af03-4636-a917-131533aacfdb
Content-Type: application/json

--- request body ---
{"handle":"qa-e46fc4091196","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8f4e5b1-af03-4636-a917-131533aacfdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_561cee25-ebef-4b25-bf71-e41c16a2813e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0a4e6ca1-731d-475d-a1e9-488f952f37c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a4e6ca1-731d-475d-a1e9-488f952f37c8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e5a7cb7b3f4","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a4e6ca1-731d-475d-a1e9-488f952f37c8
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
Location: /v1/conversations/cnv_3d9d31fd-bddf-4c38-8725-341425b2e053
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3d9d31fd-bddf-4c38-8725-341425b2e053","subject":"Error contract","status":"open","region":"eu","participants":["qa-e46fc4091196","qa-1e5a7cb7b3f4"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.606826336Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b66ad8f3-1f04-4296-b0f2-40da11a357a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66ad8f3-1f04-4296-b0f2-40da11a357a6
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 38 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b66ad8f3-1f04-4296-b0f2-40da11a357a6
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-b66ad8f3-1f04-4296-b0f2-40da11a357a6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-692db9bf-3582-4cda-9fc3-0c589ecc7716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-692db9bf-3582-4cda-9fc3-0c589ecc7716
Content-Type: application/json

--- request body ---
{"handle":"qa-1e5a7cb7b3f4","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-692db9bf-3582-4cda-9fc3-0c589ecc7716
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_281666d4-7f7d-4e0e-920c-2361d2c1ca6b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a916d92-9d56-4109-bfc3-014e9f69bbb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a916d92-9d56-4109-bfc3-014e9f69bbb4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a916d92-9d56-4109-bfc3-014e9f69bbb4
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
correlation: qa-798c863d-3abd-4e96-a898-54506b2b836b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798c863d-3abd-4e96-a898-54506b2b836b
Content-Type: application/json

--- request body ---
{"handle":"qa-1e5a7cb7b3f4","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-798c863d-3abd-4e96-a898-54506b2b836b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-798c863d-3abd-4e96-a898-54506b2b836b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27753c49-5b27-4c90-bc8f-166d7dc300f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27753c49-5b27-4c90-bc8f-166d7dc300f0
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27753c49-5b27-4c90-bc8f-166d7dc300f0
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
correlation: qa-9d74ee38-6924-44d4-8b85-62f0b45c7a0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d74ee38-6924-44d4-8b85-62f0b45c7a0f
Content-Type: application/json

--- request body ---
{"handle":"qa-e46fc4091196","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d74ee38-6924-44d4-8b85-62f0b45c7a0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d74ee38-6924-44d4-8b85-62f0b45c7a0f"}
```
