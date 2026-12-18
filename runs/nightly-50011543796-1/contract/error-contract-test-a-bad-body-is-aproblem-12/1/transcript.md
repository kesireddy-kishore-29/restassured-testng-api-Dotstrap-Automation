# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-1c8e18fc-9180-4734-b357-9251bcbcd233` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-d4cb8508-d4d5-45ae-9157-3e83e1140e45` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-eab95a25-e5d5-470f-8263-8299e1c99279` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-dbebb2a1-30d4-4be1-9c85-2db85b0ca042` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 30 | `qa-24f201da-4c63-47cd-a5cd-d37f29d02773` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-d82af943-6616-4480-a5bd-8bb8db167097` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ee33ea69-75e6-4967-96c7-4e737535635d` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-7a249d1d-6bda-4d87-b926-9de3d5bae8b0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-d10c5fa4-d3e4-4d0e-be67-454a46a5ed7d` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-5cee0e92-816b-4973-aa92-d61cf0daca0b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c8e18fc-9180-4734-b357-9251bcbcd233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c8e18fc-9180-4734-b357-9251bcbcd233
Content-Type: application/json

--- request body ---
{"handle":"qa-3d6fb504a389","displayName":"QA 3d6fb504a389","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c8e18fc-9180-4734-b357-9251bcbcd233
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Location: /v1/accounts/qa-3d6fb504a389
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73d58211-ba6f-4650-ad9f-b72d90d6f3e6","handle":"qa-3d6fb504a389","displayName":"QA 3d6fb504a389","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.934965476Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d4cb8508-d4d5-45ae-9157-3e83e1140e45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4cb8508-d4d5-45ae-9157-3e83e1140e45
Content-Type: application/json

--- request body ---
{"handle":"qa-347b74a59b7c","displayName":"QA 347b74a59b7c","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4cb8508-d4d5-45ae-9157-3e83e1140e45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Location: /v1/accounts/qa-347b74a59b7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_143007ae-ec40-4a74-9fe0-4696f8de2e84","handle":"qa-347b74a59b7c","displayName":"QA 347b74a59b7c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.997789396Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eab95a25-e5d5-470f-8263-8299e1c99279

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eab95a25-e5d5-470f-8263-8299e1c99279
Content-Type: application/json

--- request body ---
{"handle":"qa-3d6fb504a389","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-eab95a25-e5d5-470f-8263-8299e1c99279
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73d58211-ba6f-4650-ad9f-b72d90d6f3e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dbebb2a1-30d4-4be1-9c85-2db85b0ca042

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbebb2a1-30d4-4be1-9c85-2db85b0ca042
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-347b74a59b7c","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbebb2a1-30d4-4be1-9c85-2db85b0ca042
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
Location: /v1/conversations/cnv_9f4dddd5-8187-45db-993c-212af6df6710
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9f4dddd5-8187-45db-993c-212af6df6710","subject":"Error contract","status":"open","region":"eu","participants":["qa-3d6fb504a389","qa-347b74a59b7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.094445020Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9f4dddd5-8187-45db-993c-212af6df6710/messages
correlation: qa-24f201da-4c63-47cd-a5cd-d37f29d02773

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24f201da-4c63-47cd-a5cd-d37f29d02773
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24f201da-4c63-47cd-a5cd-d37f29d02773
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_9f4dddd5-8187-45db-993c-212af6df6710/messages","correlationId":"qa-24f201da-4c63-47cd-a5cd-d37f29d02773"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d82af943-6616-4480-a5bd-8bb8db167097

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d82af943-6616-4480-a5bd-8bb8db167097
Content-Type: application/json

--- request body ---
{"handle":"qa-347b74a59b7c","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d82af943-6616-4480-a5bd-8bb8db167097
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_143007ae-ec40-4a74-9fe0-4696f8de2e84"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee33ea69-75e6-4967-96c7-4e737535635d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee33ea69-75e6-4967-96c7-4e737535635d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee33ea69-75e6-4967-96c7-4e737535635d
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
correlation: qa-7a249d1d-6bda-4d87-b926-9de3d5bae8b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a249d1d-6bda-4d87-b926-9de3d5bae8b0
Content-Type: application/json

--- request body ---
{"handle":"qa-347b74a59b7c","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a249d1d-6bda-4d87-b926-9de3d5bae8b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a249d1d-6bda-4d87-b926-9de3d5bae8b0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d10c5fa4-d3e4-4d0e-be67-454a46a5ed7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d10c5fa4-d3e4-4d0e-be67-454a46a5ed7d
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d10c5fa4-d3e4-4d0e-be67-454a46a5ed7d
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
correlation: qa-5cee0e92-816b-4973-aa92-d61cf0daca0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cee0e92-816b-4973-aa92-d61cf0daca0b
Content-Type: application/json

--- request body ---
{"handle":"qa-3d6fb504a389","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cee0e92-816b-4973-aa92-d61cf0daca0b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5cee0e92-816b-4973-aa92-d61cf0daca0b"}
```
