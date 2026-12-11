# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-a9d0ddb0-9214-4207-9ad3-22c129d40820` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-282feae4-e2db-4d52-9c71-bf17c81fdc1a` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 19 | `qa-44231bcc-4d30-418c-8ad1-0197fe660430` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e2c8ec47-573c-4b88-b9b7-98c3cebcb1c4` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-7e0fde8b-d747-48ff-866b-10837a19cefc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9d0ddb0-9214-4207-9ad3-22c129d40820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9d0ddb0-9214-4207-9ad3-22c129d40820
Content-Type: application/json

--- request body ---
{"handle":"qa-7ffd8ca1a471","displayName":"QA 7ffd8ca1a471","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9d0ddb0-9214-4207-9ad3-22c129d40820
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Location: /v1/accounts/qa-7ffd8ca1a471
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21bb3d7f-27a4-48ca-bff4-be16981234bb","handle":"qa-7ffd8ca1a471","displayName":"QA 7ffd8ca1a471","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.120807828Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-282feae4-e2db-4d52-9c71-bf17c81fdc1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-282feae4-e2db-4d52-9c71-bf17c81fdc1a
Content-Type: application/json

--- request body ---
{"handle":"qa-7ffd8ca1a471","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-282feae4-e2db-4d52-9c71-bf17c81fdc1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21bb3d7f-27a4-48ca-bff4-be16981234bb"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-44231bcc-4d30-418c-8ad1-0197fe660430

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44231bcc-4d30-418c-8ad1-0197fe660430
Content-Type: application/json

--- response: 404 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44231bcc-4d30-418c-8ad1-0197fe660430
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-44231bcc-4d30-418c-8ad1-0197fe660430"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e2c8ec47-573c-4b88-b9b7-98c3cebcb1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2c8ec47-573c-4b88-b9b7-98c3cebcb1c4
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e2c8ec47-573c-4b88-b9b7-98c3cebcb1c4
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7e0fde8b-d747-48ff-866b-10837a19cefc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e0fde8b-d747-48ff-866b-10837a19cefc
Content-Type: application/json

--- request body ---
{"handle":"qa-7ffd8ca1a471","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e0fde8b-d747-48ff-866b-10837a19cefc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e0fde8b-d747-48ff-866b-10837a19cefc"}
```
