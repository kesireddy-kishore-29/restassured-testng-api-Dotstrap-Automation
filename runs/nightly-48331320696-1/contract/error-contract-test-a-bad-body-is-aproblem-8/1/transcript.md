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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-3e4fab59-dcf4-4dc5-9281-50cc965122c8` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-2e28971a-5071-4d30-a7e4-5e955fdcfb5a` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-6c79d98a-e844-4c67-94c2-ab6ca6f3992d` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-d3707f17-1ca2-4da7-857c-ebf0eba4904a` |
| 5 | `PATCH /v1/accounts/me` | 422 | 22 | `qa-701346c8-e743-4748-a6a0-8cb178b303ab` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-2b786880-4a19-4056-b254-913c9df44c4c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1f3cbcbd-0f13-4446-a1c5-26714ae3062d` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-6268f83c-75d5-4811-b75d-7a61a80417e6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-eb48a303-87f7-46d0-bb6c-4c4a5028302c` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-545828f5-76a6-43fd-acd2-e6e132f722a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e4fab59-dcf4-4dc5-9281-50cc965122c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e4fab59-dcf4-4dc5-9281-50cc965122c8
Content-Type: application/json

--- request body ---
{"handle":"qa-1f3b17144c54","displayName":"QA 1f3b17144c54","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e4fab59-dcf4-4dc5-9281-50cc965122c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Location: /v1/accounts/qa-1f3b17144c54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b263919-e295-4ff5-906c-e5552e70c61f","handle":"qa-1f3b17144c54","displayName":"QA 1f3b17144c54","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.580683680Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e28971a-5071-4d30-a7e4-5e955fdcfb5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e28971a-5071-4d30-a7e4-5e955fdcfb5a
Content-Type: application/json

--- request body ---
{"handle":"qa-a07ce92076f4","displayName":"QA a07ce92076f4","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e28971a-5071-4d30-a7e4-5e955fdcfb5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-a07ce92076f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f654e392-55f6-4159-8f9c-c49b8661ebc3","handle":"qa-a07ce92076f4","displayName":"QA a07ce92076f4","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.615174464Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6c79d98a-e844-4c67-94c2-ab6ca6f3992d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c79d98a-e844-4c67-94c2-ab6ca6f3992d
Content-Type: application/json

--- request body ---
{"handle":"qa-1f3b17144c54","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c79d98a-e844-4c67-94c2-ab6ca6f3992d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b263919-e295-4ff5-906c-e5552e70c61f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d3707f17-1ca2-4da7-857c-ebf0eba4904a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3707f17-1ca2-4da7-857c-ebf0eba4904a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a07ce92076f4","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3707f17-1ca2-4da7-857c-ebf0eba4904a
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
Location: /v1/conversations/cnv_88ddda60-78ec-4997-8ece-29b843b41c08
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_88ddda60-78ec-4997-8ece-29b843b41c08","subject":"Error contract","status":"open","region":"eu","participants":["qa-1f3b17144c54","qa-a07ce92076f4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.713345033Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-701346c8-e743-4748-a6a0-8cb178b303ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-701346c8-e743-4748-a6a0-8cb178b303ab
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-701346c8-e743-4748-a6a0-8cb178b303ab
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-701346c8-e743-4748-a6a0-8cb178b303ab","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2b786880-4a19-4056-b254-913c9df44c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b786880-4a19-4056-b254-913c9df44c4c
Content-Type: application/json

--- request body ---
{"handle":"qa-a07ce92076f4","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b786880-4a19-4056-b254-913c9df44c4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f654e392-55f6-4159-8f9c-c49b8661ebc3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1f3cbcbd-0f13-4446-a1c5-26714ae3062d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f3cbcbd-0f13-4446-a1c5-26714ae3062d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1f3cbcbd-0f13-4446-a1c5-26714ae3062d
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
correlation: qa-6268f83c-75d5-4811-b75d-7a61a80417e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6268f83c-75d5-4811-b75d-7a61a80417e6
Content-Type: application/json

--- request body ---
{"handle":"qa-a07ce92076f4","password":"****"}

--- response: 401 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6268f83c-75d5-4811-b75d-7a61a80417e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6268f83c-75d5-4811-b75d-7a61a80417e6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb48a303-87f7-46d0-bb6c-4c4a5028302c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb48a303-87f7-46d0-bb6c-4c4a5028302c
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb48a303-87f7-46d0-bb6c-4c4a5028302c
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
correlation: qa-545828f5-76a6-43fd-acd2-e6e132f722a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-545828f5-76a6-43fd-acd2-e6e132f722a4
Content-Type: application/json

--- request body ---
{"handle":"qa-1f3b17144c54","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-545828f5-76a6-43fd-acd2-e6e132f722a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-545828f5-76a6-43fd-acd2-e6e132f722a4"}
```
