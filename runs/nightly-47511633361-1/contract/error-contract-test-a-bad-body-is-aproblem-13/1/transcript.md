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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-6414e79c-2cf1-4e1a-9b4e-fd291bd85017` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-584387c4-8c7b-4e68-80f5-59c77209408d` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-ea57b43c-845e-4b3b-b5cd-832f7bf518b1` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-a2e511d4-877f-41a8-a0be-25cc0dacaee0` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 11 | `qa-8ca8487f-99f7-4ded-a2e3-410fe9a91b34` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-cef15697-271d-41b6-86c6-800aed86748a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ac181b00-cc14-45d4-9e06-01829a1e4743` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-a14afbd7-fd59-40ff-a52b-63dbff7f241c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-88249d16-f67a-4d5c-a639-2b3c41aa0e05` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-ba5a2f38-4d95-427f-a2f6-bb8df3569faa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6414e79c-2cf1-4e1a-9b4e-fd291bd85017

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6414e79c-2cf1-4e1a-9b4e-fd291bd85017
Content-Type: application/json

--- request body ---
{"handle":"qa-150b96161908","displayName":"QA 150b96161908","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6414e79c-2cf1-4e1a-9b4e-fd291bd85017
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Location: /v1/accounts/qa-150b96161908
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47a8c4cb-5389-4880-9982-584941df4304","handle":"qa-150b96161908","displayName":"QA 150b96161908","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.500753347Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-584387c4-8c7b-4e68-80f5-59c77209408d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584387c4-8c7b-4e68-80f5-59c77209408d
Content-Type: application/json

--- request body ---
{"handle":"qa-7b73158e8c1e","displayName":"QA 7b73158e8c1e","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-584387c4-8c7b-4e68-80f5-59c77209408d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Location: /v1/accounts/qa-7b73158e8c1e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61224bf6-8498-4ede-8d5c-2c4210eeb07e","handle":"qa-7b73158e8c1e","displayName":"QA 7b73158e8c1e","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.575542003Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ea57b43c-845e-4b3b-b5cd-832f7bf518b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea57b43c-845e-4b3b-b5cd-832f7bf518b1
Content-Type: application/json

--- request body ---
{"handle":"qa-150b96161908","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea57b43c-845e-4b3b-b5cd-832f7bf518b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47a8c4cb-5389-4880-9982-584941df4304"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a2e511d4-877f-41a8-a0be-25cc0dacaee0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e511d4-877f-41a8-a0be-25cc0dacaee0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b73158e8c1e","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2e511d4-877f-41a8-a0be-25cc0dacaee0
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
Location: /v1/conversations/cnv_3cf980e1-560e-4ff6-aee0-79226408895f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3cf980e1-560e-4ff6-aee0-79226408895f","subject":"Error contract","status":"open","region":"eu","participants":["qa-150b96161908","qa-7b73158e8c1e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.638685811Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3cf980e1-560e-4ff6-aee0-79226408895f/messages
correlation: qa-8ca8487f-99f7-4ded-a2e3-410fe9a91b34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca8487f-99f7-4ded-a2e3-410fe9a91b34
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ca8487f-99f7-4ded-a2e3-410fe9a91b34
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_3cf980e1-560e-4ff6-aee0-79226408895f/messages","correlationId":"qa-8ca8487f-99f7-4ded-a2e3-410fe9a91b34"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cef15697-271d-41b6-86c6-800aed86748a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef15697-271d-41b6-86c6-800aed86748a
Content-Type: application/json

--- request body ---
{"handle":"qa-7b73158e8c1e","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-cef15697-271d-41b6-86c6-800aed86748a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61224bf6-8498-4ede-8d5c-2c4210eeb07e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac181b00-cc14-45d4-9e06-01829a1e4743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac181b00-cc14-45d4-9e06-01829a1e4743
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac181b00-cc14-45d4-9e06-01829a1e4743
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
correlation: qa-a14afbd7-fd59-40ff-a52b-63dbff7f241c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a14afbd7-fd59-40ff-a52b-63dbff7f241c
Content-Type: application/json

--- request body ---
{"handle":"qa-7b73158e8c1e","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a14afbd7-fd59-40ff-a52b-63dbff7f241c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a14afbd7-fd59-40ff-a52b-63dbff7f241c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88249d16-f67a-4d5c-a639-2b3c41aa0e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88249d16-f67a-4d5c-a639-2b3c41aa0e05
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88249d16-f67a-4d5c-a639-2b3c41aa0e05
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
correlation: qa-ba5a2f38-4d95-427f-a2f6-bb8df3569faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba5a2f38-4d95-427f-a2f6-bb8df3569faa
Content-Type: application/json

--- request body ---
{"handle":"qa-150b96161908","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba5a2f38-4d95-427f-a2f6-bb8df3569faa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba5a2f38-4d95-427f-a2f6-bb8df3569faa"}
```
