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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-472c692e-0a66-4cd7-9af3-1a1e81a01672` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-27a0853f-1c34-4fce-93b1-54ca8035e88d` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-3bdce910-c40d-4b97-aebe-65df4a7e84e4` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-f160f621-4448-450e-b5c9-d52ed10dbade` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 14 | `qa-bcf85894-005e-4153-8795-7295aa53a166` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-409431e3-334c-4cb1-af11-d6d537417f77` |
| 7 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-90566410-3ca0-4794-90ab-7b5ecd60a9bb` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-ff05c2bb-4afb-48d7-8cf8-114b9969346b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-94463f3f-4cd4-4750-9fed-7048d208e53e` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-b1838b70-eb1c-4c44-aa6a-70df9e9ea363` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-472c692e-0a66-4cd7-9af3-1a1e81a01672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472c692e-0a66-4cd7-9af3-1a1e81a01672
Content-Type: application/json

--- request body ---
{"handle":"qa-11c845ef2e7c","displayName":"QA 11c845ef2e7c","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-472c692e-0a66-4cd7-9af3-1a1e81a01672
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Location: /v1/accounts/qa-11c845ef2e7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa0a8ac5-36e5-4c60-b14b-2b55809ff3a6","handle":"qa-11c845ef2e7c","displayName":"QA 11c845ef2e7c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.986303125Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-27a0853f-1c34-4fce-93b1-54ca8035e88d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a0853f-1c34-4fce-93b1-54ca8035e88d
Content-Type: application/json

--- request body ---
{"handle":"qa-1fcd3bb3e330","displayName":"QA 1fcd3bb3e330","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a0853f-1c34-4fce-93b1-54ca8035e88d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Location: /v1/accounts/qa-1fcd3bb3e330
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60896f4b-4afa-4a4e-9c1b-5bbd2b078931","handle":"qa-1fcd3bb3e330","displayName":"QA 1fcd3bb3e330","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.024779046Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3bdce910-c40d-4b97-aebe-65df4a7e84e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bdce910-c40d-4b97-aebe-65df4a7e84e4
Content-Type: application/json

--- request body ---
{"handle":"qa-11c845ef2e7c","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bdce910-c40d-4b97-aebe-65df4a7e84e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa0a8ac5-36e5-4c60-b14b-2b55809ff3a6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f160f621-4448-450e-b5c9-d52ed10dbade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f160f621-4448-450e-b5c9-d52ed10dbade
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1fcd3bb3e330","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f160f621-4448-450e-b5c9-d52ed10dbade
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
Location: /v1/conversations/cnv_ed9939c9-6545-4fdd-942d-c29baeb31a54
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ed9939c9-6545-4fdd-942d-c29baeb31a54","subject":"Error contract","status":"open","region":"eu","participants":["qa-11c845ef2e7c","qa-1fcd3bb3e330"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.118172070Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ed9939c9-6545-4fdd-942d-c29baeb31a54/messages
correlation: qa-bcf85894-005e-4153-8795-7295aa53a166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf85894-005e-4153-8795-7295aa53a166
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcf85894-005e-4153-8795-7295aa53a166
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_ed9939c9-6545-4fdd-942d-c29baeb31a54/messages","correlationId":"qa-bcf85894-005e-4153-8795-7295aa53a166"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-409431e3-334c-4cb1-af11-d6d537417f77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-409431e3-334c-4cb1-af11-d6d537417f77
Content-Type: application/json

--- request body ---
{"handle":"qa-1fcd3bb3e330","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-409431e3-334c-4cb1-af11-d6d537417f77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60896f4b-4afa-4a4e-9c1b-5bbd2b078931"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90566410-3ca0-4794-90ab-7b5ecd60a9bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90566410-3ca0-4794-90ab-7b5ecd60a9bb
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90566410-3ca0-4794-90ab-7b5ecd60a9bb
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
correlation: qa-ff05c2bb-4afb-48d7-8cf8-114b9969346b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff05c2bb-4afb-48d7-8cf8-114b9969346b
Content-Type: application/json

--- request body ---
{"handle":"qa-1fcd3bb3e330","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff05c2bb-4afb-48d7-8cf8-114b9969346b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff05c2bb-4afb-48d7-8cf8-114b9969346b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94463f3f-4cd4-4750-9fed-7048d208e53e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94463f3f-4cd4-4750-9fed-7048d208e53e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94463f3f-4cd4-4750-9fed-7048d208e53e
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
correlation: qa-b1838b70-eb1c-4c44-aa6a-70df9e9ea363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1838b70-eb1c-4c44-aa6a-70df9e9ea363
Content-Type: application/json

--- request body ---
{"handle":"qa-11c845ef2e7c","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1838b70-eb1c-4c44-aa6a-70df9e9ea363
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1838b70-eb1c-4c44-aa6a-70df9e9ea363"}
```
