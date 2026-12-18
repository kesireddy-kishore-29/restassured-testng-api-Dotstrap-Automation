# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-e0473e92-4aeb-4562-bf3e-83b1e5279090` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-8022ec1d-9313-4c45-8c6b-37094029beae` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-e45da153-1913-42d7-bdb1-a611a069290d` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-1d11d724-ed44-4ab4-9774-519ec2ef2de1` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 30 | `qa-90a9b93b-3aad-4d15-bc40-78734bc92272` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-f1a9a33c-bd82-471f-bd4a-29a6e9385791` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-165c7a13-e87b-4bcf-bf8c-526b7d0bcad8` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-4fb98dde-93a5-414d-9ea5-9aabbd7446e8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-289dd86c-4da9-4ea5-a614-4930094ba06a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-acb5f071-b924-42c4-b835-8db9724d1af6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0473e92-4aeb-4562-bf3e-83b1e5279090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0473e92-4aeb-4562-bf3e-83b1e5279090
Content-Type: application/json

--- request body ---
{"handle":"qa-13c4cd71b658","displayName":"QA 13c4cd71b658","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0473e92-4aeb-4562-bf3e-83b1e5279090
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Location: /v1/accounts/qa-13c4cd71b658
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e827975-5a4a-455b-828f-14a750e5b38d","handle":"qa-13c4cd71b658","displayName":"QA 13c4cd71b658","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.447956538Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8022ec1d-9313-4c45-8c6b-37094029beae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8022ec1d-9313-4c45-8c6b-37094029beae
Content-Type: application/json

--- request body ---
{"handle":"qa-cff9e7f306a4","displayName":"QA cff9e7f306a4","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8022ec1d-9313-4c45-8c6b-37094029beae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Location: /v1/accounts/qa-cff9e7f306a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f01f391-3304-4a47-82c3-b2dbc79de824","handle":"qa-cff9e7f306a4","displayName":"QA cff9e7f306a4","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.506287032Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e45da153-1913-42d7-bdb1-a611a069290d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e45da153-1913-42d7-bdb1-a611a069290d
Content-Type: application/json

--- request body ---
{"handle":"qa-13c4cd71b658","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e45da153-1913-42d7-bdb1-a611a069290d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e827975-5a4a-455b-828f-14a750e5b38d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1d11d724-ed44-4ab4-9774-519ec2ef2de1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d11d724-ed44-4ab4-9774-519ec2ef2de1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cff9e7f306a4","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d11d724-ed44-4ab4-9774-519ec2ef2de1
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
Location: /v1/conversations/cnv_5ad488c9-759c-43e8-81ad-ad04071704f8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5ad488c9-759c-43e8-81ad-ad04071704f8","subject":"Error contract","status":"open","region":"eu","participants":["qa-13c4cd71b658","qa-cff9e7f306a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.617642263Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5ad488c9-759c-43e8-81ad-ad04071704f8/messages
correlation: qa-90a9b93b-3aad-4d15-bc40-78734bc92272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90a9b93b-3aad-4d15-bc40-78734bc92272
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90a9b93b-3aad-4d15-bc40-78734bc92272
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_5ad488c9-759c-43e8-81ad-ad04071704f8/messages","correlationId":"qa-90a9b93b-3aad-4d15-bc40-78734bc92272"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f1a9a33c-bd82-471f-bd4a-29a6e9385791

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1a9a33c-bd82-471f-bd4a-29a6e9385791
Content-Type: application/json

--- request body ---
{"handle":"qa-cff9e7f306a4","password":"****"}

--- response: 200 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1a9a33c-bd82-471f-bd4a-29a6e9385791
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f01f391-3304-4a47-82c3-b2dbc79de824"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-165c7a13-e87b-4bcf-bf8c-526b7d0bcad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165c7a13-e87b-4bcf-bf8c-526b7d0bcad8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-165c7a13-e87b-4bcf-bf8c-526b7d0bcad8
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
correlation: qa-4fb98dde-93a5-414d-9ea5-9aabbd7446e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb98dde-93a5-414d-9ea5-9aabbd7446e8
Content-Type: application/json

--- request body ---
{"handle":"qa-cff9e7f306a4","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fb98dde-93a5-414d-9ea5-9aabbd7446e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4fb98dde-93a5-414d-9ea5-9aabbd7446e8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-289dd86c-4da9-4ea5-a614-4930094ba06a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-289dd86c-4da9-4ea5-a614-4930094ba06a
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-289dd86c-4da9-4ea5-a614-4930094ba06a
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
correlation: qa-acb5f071-b924-42c4-b835-8db9724d1af6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acb5f071-b924-42c4-b835-8db9724d1af6
Content-Type: application/json

--- request body ---
{"handle":"qa-13c4cd71b658","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acb5f071-b924-42c4-b835-8db9724d1af6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-acb5f071-b924-42c4-b835-8db9724d1af6"}
```
