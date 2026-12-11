# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-6099e5b3-d5a0-40f5-9983-5649ec5f576a` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-66971d13-d6bb-4d6d-b465-800f49e8184f` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-2eaab88e-f025-4319-a780-fbd2e2631256` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-3d30068d-dcad-4169-b539-1702695276d1` |
| 5 | `POST /v1/auth/token` | 415 | 51 | `qa-f6fb6271-6c06-41e3-bf51-4762ff3d9618` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-31a85677-3136-4f1e-9d75-8e250448cd1f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8c8ccf6d-6762-4a65-83cd-88d80896e172` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-b969efbd-04f9-4e03-ae3c-ff7deaac9a20` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f57e9332-768b-40df-a852-cafb1648f615` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-575a30fc-7f0d-4e51-b262-4530dedc5e0e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6099e5b3-d5a0-40f5-9983-5649ec5f576a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6099e5b3-d5a0-40f5-9983-5649ec5f576a
Content-Type: application/json

--- request body ---
{"handle":"qa-eb6b135f6052","displayName":"QA eb6b135f6052","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6099e5b3-d5a0-40f5-9983-5649ec5f576a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-eb6b135f6052
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7dcba1dd-f320-4259-97af-8120c30e74d0","handle":"qa-eb6b135f6052","displayName":"QA eb6b135f6052","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.953391204Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-66971d13-d6bb-4d6d-b465-800f49e8184f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66971d13-d6bb-4d6d-b465-800f49e8184f
Content-Type: application/json

--- request body ---
{"handle":"qa-26f249f8da17","displayName":"QA 26f249f8da17","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-66971d13-d6bb-4d6d-b465-800f49e8184f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-26f249f8da17
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7622bce7-6f09-4fac-8583-ee0c86082154","handle":"qa-26f249f8da17","displayName":"QA 26f249f8da17","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.994723019Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2eaab88e-f025-4319-a780-fbd2e2631256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eaab88e-f025-4319-a780-fbd2e2631256
Content-Type: application/json

--- request body ---
{"handle":"qa-eb6b135f6052","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eaab88e-f025-4319-a780-fbd2e2631256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7dcba1dd-f320-4259-97af-8120c30e74d0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3d30068d-dcad-4169-b539-1702695276d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d30068d-dcad-4169-b539-1702695276d1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-26f249f8da17","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d30068d-dcad-4169-b539-1702695276d1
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
Location: /v1/conversations/cnv_86fd9412-9af6-4515-90c2-7c85ce2f8642
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_86fd9412-9af6-4515-90c2-7c85ce2f8642","subject":"Error contract","status":"open","region":"eu","participants":["qa-eb6b135f6052","qa-26f249f8da17"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.047020282Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f6fb6271-6c06-41e3-bf51-4762ff3d9618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6fb6271-6c06-41e3-bf51-4762ff3d9618
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 51 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f6fb6271-6c06-41e3-bf51-4762ff3d9618
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-f6fb6271-6c06-41e3-bf51-4762ff3d9618"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31a85677-3136-4f1e-9d75-8e250448cd1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a85677-3136-4f1e-9d75-8e250448cd1f
Content-Type: application/json

--- request body ---
{"handle":"qa-26f249f8da17","password":"****"}

--- response: 200 in 71 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-31a85677-3136-4f1e-9d75-8e250448cd1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7622bce7-6f09-4fac-8583-ee0c86082154"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8c8ccf6d-6762-4a65-83cd-88d80896e172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c8ccf6d-6762-4a65-83cd-88d80896e172
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8c8ccf6d-6762-4a65-83cd-88d80896e172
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
correlation: qa-b969efbd-04f9-4e03-ae3c-ff7deaac9a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b969efbd-04f9-4e03-ae3c-ff7deaac9a20
Content-Type: application/json

--- request body ---
{"handle":"qa-26f249f8da17","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b969efbd-04f9-4e03-ae3c-ff7deaac9a20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b969efbd-04f9-4e03-ae3c-ff7deaac9a20"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f57e9332-768b-40df-a852-cafb1648f615

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f57e9332-768b-40df-a852-cafb1648f615
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f57e9332-768b-40df-a852-cafb1648f615
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-575a30fc-7f0d-4e51-b262-4530dedc5e0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-575a30fc-7f0d-4e51-b262-4530dedc5e0e
Content-Type: application/json

--- request body ---
{"handle":"qa-eb6b135f6052","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-575a30fc-7f0d-4e51-b262-4530dedc5e0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-575a30fc-7f0d-4e51-b262-4530dedc5e0e"}
```
