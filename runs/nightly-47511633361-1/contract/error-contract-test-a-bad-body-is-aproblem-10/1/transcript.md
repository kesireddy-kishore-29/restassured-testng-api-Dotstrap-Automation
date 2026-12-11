# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-b56c6fb4-42c1-47f3-8979-6181e6168524` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-c1ae29c5-3a20-4063-8c0e-4699e895a874` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-0570d838-0ccb-48b0-805e-72f355814e0a` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-efe25e83-d844-4a56-a94f-894ee5090a2b` |
| 5 | `POST /v1/conversations` | 415 | 16 | `qa-14fbdfe8-545e-44cc-a12b-c9feb6d2d229` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-e7177d81-29b1-43c6-a894-71b868c4d801` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-c54fe801-9c4d-44b2-a663-eb95d7baefb7` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-66efb617-e936-4b92-bbf7-f8ad60efcd70` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-79264327-065b-44b7-a6ae-1ca21846f8d8` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-7f06a2f8-6040-45f0-84ec-2f834b73da4d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b56c6fb4-42c1-47f3-8979-6181e6168524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b56c6fb4-42c1-47f3-8979-6181e6168524
Content-Type: application/json

--- request body ---
{"handle":"qa-af0fac08f445","displayName":"QA af0fac08f445","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b56c6fb4-42c1-47f3-8979-6181e6168524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Location: /v1/accounts/qa-af0fac08f445
X-Served-Region: eu
Content-Length: 181

{"id":"acc_374293a6-def0-4038-9572-ba8787b03262","handle":"qa-af0fac08f445","displayName":"QA af0fac08f445","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.119110778Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c1ae29c5-3a20-4063-8c0e-4699e895a874

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1ae29c5-3a20-4063-8c0e-4699e895a874
Content-Type: application/json

--- request body ---
{"handle":"qa-962004f29b01","displayName":"QA 962004f29b01","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1ae29c5-3a20-4063-8c0e-4699e895a874
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Location: /v1/accounts/qa-962004f29b01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf3354c9-a55b-4171-b692-b58719d42015","handle":"qa-962004f29b01","displayName":"QA 962004f29b01","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.147712166Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0570d838-0ccb-48b0-805e-72f355814e0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0570d838-0ccb-48b0-805e-72f355814e0a
Content-Type: application/json

--- request body ---
{"handle":"qa-af0fac08f445","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0570d838-0ccb-48b0-805e-72f355814e0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_374293a6-def0-4038-9572-ba8787b03262"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-efe25e83-d844-4a56-a94f-894ee5090a2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efe25e83-d844-4a56-a94f-894ee5090a2b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-962004f29b01","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-efe25e83-d844-4a56-a94f-894ee5090a2b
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
Location: /v1/conversations/cnv_c0cf813d-262f-4821-b129-0cf5dddc061b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c0cf813d-262f-4821-b129-0cf5dddc061b","subject":"Error contract","status":"open","region":"eu","participants":["qa-af0fac08f445","qa-962004f29b01"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.206415950Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-14fbdfe8-545e-44cc-a12b-c9feb6d2d229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14fbdfe8-545e-44cc-a12b-c9feb6d2d229
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14fbdfe8-545e-44cc-a12b-c9feb6d2d229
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-14fbdfe8-545e-44cc-a12b-c9feb6d2d229"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e7177d81-29b1-43c6-a894-71b868c4d801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7177d81-29b1-43c6-a894-71b868c4d801
Content-Type: application/json

--- request body ---
{"handle":"qa-962004f29b01","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7177d81-29b1-43c6-a894-71b868c4d801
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf3354c9-a55b-4171-b692-b58719d42015"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c54fe801-9c4d-44b2-a663-eb95d7baefb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c54fe801-9c4d-44b2-a663-eb95d7baefb7
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c54fe801-9c4d-44b2-a663-eb95d7baefb7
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
correlation: qa-66efb617-e936-4b92-bbf7-f8ad60efcd70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66efb617-e936-4b92-bbf7-f8ad60efcd70
Content-Type: application/json

--- request body ---
{"handle":"qa-962004f29b01","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66efb617-e936-4b92-bbf7-f8ad60efcd70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66efb617-e936-4b92-bbf7-f8ad60efcd70"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79264327-065b-44b7-a6ae-1ca21846f8d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79264327-065b-44b7-a6ae-1ca21846f8d8
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79264327-065b-44b7-a6ae-1ca21846f8d8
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
correlation: qa-7f06a2f8-6040-45f0-84ec-2f834b73da4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f06a2f8-6040-45f0-84ec-2f834b73da4d
Content-Type: application/json

--- request body ---
{"handle":"qa-af0fac08f445","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f06a2f8-6040-45f0-84ec-2f834b73da4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f06a2f8-6040-45f0-84ec-2f834b73da4d"}
```
