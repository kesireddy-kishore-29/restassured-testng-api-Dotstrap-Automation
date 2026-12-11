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
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-ae595278-4362-43b6-83ad-f1cded669e99` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-88ac911a-b5cd-4bfd-9fa5-10b512788102` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-8f63ea2c-d72d-485a-b753-51463c5dba98` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-1f1f8603-1778-4b1b-b7f4-c884cdde5633` |
| 5 | `PATCH /v1/accounts/me` | 415 | 12 | `qa-77373d0c-9931-4bfc-b67e-6e78a2d9df7e` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-9a32ae79-622d-412a-9450-4588087e9588` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-a36705b7-4b7e-42ee-a8c0-a8586e469272` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-09c0bfba-8c2f-40dd-bf61-9f008f1b71dc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-7f684487-b07f-4883-b7a2-f5ed425200f8` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-802ea1c5-06cd-4db5-b050-76c5c4d56181` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae595278-4362-43b6-83ad-f1cded669e99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae595278-4362-43b6-83ad-f1cded669e99
Content-Type: application/json

--- request body ---
{"handle":"qa-fc3336a54e97","displayName":"QA fc3336a54e97","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae595278-4362-43b6-83ad-f1cded669e99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Location: /v1/accounts/qa-fc3336a54e97
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9b820564-ea24-4a16-a9fe-15be6b5daeab","handle":"qa-fc3336a54e97","displayName":"QA fc3336a54e97","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.904888078Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-88ac911a-b5cd-4bfd-9fa5-10b512788102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ac911a-b5cd-4bfd-9fa5-10b512788102
Content-Type: application/json

--- request body ---
{"handle":"qa-1d5d25e1349c","displayName":"QA 1d5d25e1349c","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-88ac911a-b5cd-4bfd-9fa5-10b512788102
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Location: /v1/accounts/qa-1d5d25e1349c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d208cbec-5571-40a7-a13e-8de73d28b2bc","handle":"qa-1d5d25e1349c","displayName":"QA 1d5d25e1349c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.960657096Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8f63ea2c-d72d-485a-b753-51463c5dba98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f63ea2c-d72d-485a-b753-51463c5dba98
Content-Type: application/json

--- request body ---
{"handle":"qa-fc3336a54e97","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f63ea2c-d72d-485a-b753-51463c5dba98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9b820564-ea24-4a16-a9fe-15be6b5daeab"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1f1f8603-1778-4b1b-b7f4-c884cdde5633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f1f8603-1778-4b1b-b7f4-c884cdde5633
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1d5d25e1349c","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f1f8603-1778-4b1b-b7f4-c884cdde5633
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
Location: /v1/conversations/cnv_c478116e-78d8-4f61-a96e-d4283b4042e3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c478116e-78d8-4f61-a96e-d4283b4042e3","subject":"Error contract","status":"open","region":"eu","participants":["qa-fc3336a54e97","qa-1d5d25e1349c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.059464679Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-77373d0c-9931-4bfc-b67e-6e78a2d9df7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77373d0c-9931-4bfc-b67e-6e78a2d9df7e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77373d0c-9931-4bfc-b67e-6e78a2d9df7e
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-77373d0c-9931-4bfc-b67e-6e78a2d9df7e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9a32ae79-622d-412a-9450-4588087e9588

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a32ae79-622d-412a-9450-4588087e9588
Content-Type: application/json

--- request body ---
{"handle":"qa-1d5d25e1349c","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a32ae79-622d-412a-9450-4588087e9588
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d208cbec-5571-40a7-a13e-8de73d28b2bc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a36705b7-4b7e-42ee-a8c0-a8586e469272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a36705b7-4b7e-42ee-a8c0-a8586e469272
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a36705b7-4b7e-42ee-a8c0-a8586e469272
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
correlation: qa-09c0bfba-8c2f-40dd-bf61-9f008f1b71dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c0bfba-8c2f-40dd-bf61-9f008f1b71dc
Content-Type: application/json

--- request body ---
{"handle":"qa-1d5d25e1349c","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09c0bfba-8c2f-40dd-bf61-9f008f1b71dc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09c0bfba-8c2f-40dd-bf61-9f008f1b71dc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f684487-b07f-4883-b7a2-f5ed425200f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f684487-b07f-4883-b7a2-f5ed425200f8
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f684487-b07f-4883-b7a2-f5ed425200f8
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
correlation: qa-802ea1c5-06cd-4db5-b050-76c5c4d56181

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-802ea1c5-06cd-4db5-b050-76c5c4d56181
Content-Type: application/json

--- request body ---
{"handle":"qa-fc3336a54e97","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-802ea1c5-06cd-4db5-b050-76c5c4d56181
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-802ea1c5-06cd-4db5-b050-76c5c4d56181"}
```
