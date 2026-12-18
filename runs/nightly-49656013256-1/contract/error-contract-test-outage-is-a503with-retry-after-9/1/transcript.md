# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-7449c915-ebdb-48dc-8252-bfe0b6e6ff03` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-2e92b16f-d330-4507-a8b5-863d5e33f81d` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-7826010c-c1c8-4478-bf78-b30408df742d` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-0d16f224-500f-4708-81b0-49edab3296e7` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 34 | `qa-d5b58734-fb8f-4e54-994b-142f64e34c88` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-a0d5215e-5ff0-48fd-9b5b-f0332b407af4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-892b6def-e518-4bab-8de2-6d87d59943a7` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-021dae4e-ba30-4bac-908f-034217d10da6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-be49a91b-0000-429f-a742-6cd4163df3c5` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-094e78b9-e49b-4ed1-9ddc-cd90de74224c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7449c915-ebdb-48dc-8252-bfe0b6e6ff03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7449c915-ebdb-48dc-8252-bfe0b6e6ff03
Content-Type: application/json

--- request body ---
{"handle":"qa-ace1ef77bafe","displayName":"QA ace1ef77bafe","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7449c915-ebdb-48dc-8252-bfe0b6e6ff03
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
Location: /v1/accounts/qa-ace1ef77bafe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d3c352a-48ec-4d9e-a11d-250d4c389c3f","handle":"qa-ace1ef77bafe","displayName":"QA ace1ef77bafe","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.086788133Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e92b16f-d330-4507-a8b5-863d5e33f81d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e92b16f-d330-4507-a8b5-863d5e33f81d
Content-Type: application/json

--- request body ---
{"handle":"qa-80b0a0fb4f72","displayName":"QA 80b0a0fb4f72","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e92b16f-d330-4507-a8b5-863d5e33f81d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Location: /v1/accounts/qa-80b0a0fb4f72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d69f284d-63dc-4c1d-a60d-b689500a2035","handle":"qa-80b0a0fb4f72","displayName":"QA 80b0a0fb4f72","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.155773793Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7826010c-c1c8-4478-bf78-b30408df742d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7826010c-c1c8-4478-bf78-b30408df742d
Content-Type: application/json

--- request body ---
{"handle":"qa-ace1ef77bafe","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7826010c-c1c8-4478-bf78-b30408df742d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d3c352a-48ec-4d9e-a11d-250d4c389c3f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0d16f224-500f-4708-81b0-49edab3296e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d16f224-500f-4708-81b0-49edab3296e7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-80b0a0fb4f72","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d16f224-500f-4708-81b0-49edab3296e7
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
Location: /v1/conversations/cnv_03b6638c-1da7-461c-9e0d-1dbeb89e7445
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_03b6638c-1da7-461c-9e0d-1dbeb89e7445","subject":"Error contract","status":"open","region":"eu","participants":["qa-ace1ef77bafe","qa-80b0a0fb4f72"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.244455271Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_03b6638c-1da7-461c-9e0d-1dbeb89e7445/messages
correlation: qa-d5b58734-fb8f-4e54-994b-142f64e34c88

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c95fe4f5-7b2e-4b49-a21d-57cf0fbd5dc5
X-Correlation-Id: qa-d5b58734-fb8f-4e54-994b-142f64e34c88
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5b58734-fb8f-4e54-994b-142f64e34c88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_03b6638c-1da7-461c-9e0d-1dbeb89e7445/messages","correlationId":"qa-d5b58734-fb8f-4e54-994b-142f64e34c88"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a0d5215e-5ff0-48fd-9b5b-f0332b407af4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0d5215e-5ff0-48fd-9b5b-f0332b407af4
Content-Type: application/json

--- request body ---
{"handle":"qa-80b0a0fb4f72","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0d5215e-5ff0-48fd-9b5b-f0332b407af4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d69f284d-63dc-4c1d-a60d-b689500a2035"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-892b6def-e518-4bab-8de2-6d87d59943a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-892b6def-e518-4bab-8de2-6d87d59943a7
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-892b6def-e518-4bab-8de2-6d87d59943a7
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
correlation: qa-021dae4e-ba30-4bac-908f-034217d10da6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-021dae4e-ba30-4bac-908f-034217d10da6
Content-Type: application/json

--- request body ---
{"handle":"qa-80b0a0fb4f72","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-021dae4e-ba30-4bac-908f-034217d10da6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-021dae4e-ba30-4bac-908f-034217d10da6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be49a91b-0000-429f-a742-6cd4163df3c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be49a91b-0000-429f-a742-6cd4163df3c5
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be49a91b-0000-429f-a742-6cd4163df3c5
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-094e78b9-e49b-4ed1-9ddc-cd90de74224c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-094e78b9-e49b-4ed1-9ddc-cd90de74224c
Content-Type: application/json

--- request body ---
{"handle":"qa-ace1ef77bafe","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-094e78b9-e49b-4ed1-9ddc-cd90de74224c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-094e78b9-e49b-4ed1-9ddc-cd90de74224c"}
```
