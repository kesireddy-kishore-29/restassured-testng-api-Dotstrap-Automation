# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 314 | `qa-75b509c4-17f2-4be6-bbf1-c389607718f4` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-f48e0bed-6b4f-44b3-852c-e3c7390c3757` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-97217947-6a75-45f9-bddf-7b7dd0350d70` |
| 4 | `POST /v1/credits/purchases` | 201 | 33 | `qa-dee56bef-ee64-476e-949f-1ffe875cfdc5` |
| 5 | `POST /v1/auth/token` | 200 | 11 | `qa-855fe6d8-df98-4a02-b07d-cff96b7fa60c` |
| 6 | `POST /v1/credits/purchases` | 201 | 17 | `qa-0e539767-8f28-4146-9974-c61e4dbd4680` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-9b6b0071-2e9d-4823-bd11-eae600dcc55b` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-1f1507db-e8bf-41fb-b49d-18bde19b6e1f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-0f5199d0-6cc1-4ffe-ad33-8ff5dec7f2dd` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-02d2946d-dfee-4bb9-a869-f8327293f557` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75b509c4-17f2-4be6-bbf1-c389607718f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b509c4-17f2-4be6-bbf1-c389607718f4
Content-Type: application/json

--- request body ---
{"handle":"qa-e570299217d8","displayName":"QA e570299217d8","password":"****","region":"eu"}

--- response: 201 in 314 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b509c4-17f2-4be6-bbf1-c389607718f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-e570299217d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e3981ad-bce2-40a1-a730-733eecb64d5a","handle":"qa-e570299217d8","displayName":"QA e570299217d8","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.789587895Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f48e0bed-6b4f-44b3-852c-e3c7390c3757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f48e0bed-6b4f-44b3-852c-e3c7390c3757
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5e80e593aa","displayName":"QA fb5e80e593aa","password":"****","region":"us"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f48e0bed-6b4f-44b3-852c-e3c7390c3757
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-fb5e80e593aa
X-Served-Region: us
Content-Length: 181

{"id":"acc_82e862a1-f393-4b64-ba0f-45a087b9cd69","handle":"qa-fb5e80e593aa","displayName":"QA fb5e80e593aa","region":"us","role":"user","createdAt":"2026-12-04T03:19:50.100472834Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-97217947-6a75-45f9-bddf-7b7dd0350d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97217947-6a75-45f9-bddf-7b7dd0350d70
Content-Type: application/json

--- request body ---
{"handle":"qa-e570299217d8","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-97217947-6a75-45f9-bddf-7b7dd0350d70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e3981ad-bce2-40a1-a730-733eecb64d5a"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dee56bef-ee64-476e-949f-1ffe875cfdc5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1d3b0b8af2c140b39f575b2907da763a
X-Correlation-Id: qa-dee56bef-ee64-476e-949f-1ffe875cfdc5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-dee56bef-ee64-476e-949f-1ffe875cfdc5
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
Location: /v1/credits/purchases/pur_bb1e5421-37fb-4ea4-9d5e-4310995d57d8
Content-Length: 144

{"id":"pur_bb1e5421-37fb-4ea4-9d5e-4310995d57d8","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.237971789Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-855fe6d8-df98-4a02-b07d-cff96b7fa60c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-855fe6d8-df98-4a02-b07d-cff96b7fa60c
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5e80e593aa","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-855fe6d8-df98-4a02-b07d-cff96b7fa60c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82e862a1-f393-4b64-ba0f-45a087b9cd69"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0e539767-8f28-4146-9974-c61e4dbd4680

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1d3b0b8af2c140b39f575b2907da763a
X-Correlation-Id: qa-0e539767-8f28-4146-9974-c61e4dbd4680
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e539767-8f28-4146-9974-c61e4dbd4680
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_03c527d8-eaf3-4c55-b472-1fede941f1d9
Content-Length: 144

{"id":"pur_03c527d8-eaf3-4c55-b472-1fede941f1d9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.303824213Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b6b0071-2e9d-4823-bd11-eae600dcc55b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b6b0071-2e9d-4823-bd11-eae600dcc55b
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b6b0071-2e9d-4823-bd11-eae600dcc55b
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-1f1507db-e8bf-41fb-b49d-18bde19b6e1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f1507db-e8bf-41fb-b49d-18bde19b6e1f
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5e80e593aa","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f1507db-e8bf-41fb-b49d-18bde19b6e1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f1507db-e8bf-41fb-b49d-18bde19b6e1f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f5199d0-6cc1-4ffe-ad33-8ff5dec7f2dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f5199d0-6cc1-4ffe-ad33-8ff5dec7f2dd
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f5199d0-6cc1-4ffe-ad33-8ff5dec7f2dd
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
correlation: qa-02d2946d-dfee-4bb9-a869-f8327293f557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02d2946d-dfee-4bb9-a869-f8327293f557
Content-Type: application/json

--- request body ---
{"handle":"qa-e570299217d8","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02d2946d-dfee-4bb9-a869-f8327293f557
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02d2946d-dfee-4bb9-a869-f8327293f557"}
```
