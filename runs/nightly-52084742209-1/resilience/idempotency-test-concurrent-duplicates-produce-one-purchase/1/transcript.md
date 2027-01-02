# Transcript: Six concurrent duplicates: one purchase, five replays, one charge

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#concurrentDuplicatesProduceOnePurchase` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 17 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 428 | `qa-91697095-7948-47cc-aa69-88aa9f924ba3` |
| 4 | `POST /v1/auth/token` | 200 | 65 | `qa-60cd1706-19f7-4d57-89bb-71cb1a78e1f5` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-45158e30-ca57-4b06-8690-02f29144abdf` |
| 3 | `POST /v1/auth/token` | 200 | 76 | `qa-55c3167a-17c0-417e-89d7-63c9f2968c08` |
| 6 | `POST /v1/auth/token` | 200 | 66 | `qa-21f2a1f2-b802-4bac-84a5-113570c93659` |
| 5 | `POST /v1/auth/token` | 200 | 76 | `qa-961ea538-a76b-4c92-8a9f-e88603ce3d03` |
| 7 | `POST /v1/auth/token` | 200 | 71 | `qa-8c105e6f-a2f9-4d56-832f-789b1475f928` |
| 9 | `POST /v1/credits/purchases` | 200 | 64 | `qa-1119ccd6-7268-4016-8de8-db7e919613a0` |
| 12 | `POST /v1/credits/purchases` | 200 | 60 | `qa-c0a0a8f9-d9f5-441d-a575-45b1031ef945` |
| 8 | `POST /v1/credits/purchases` | 200 | 69 | `qa-0a5bcac8-b268-4bf6-9433-9aa435467ea0` |
| 13 | `POST /v1/credits/purchases` | 200 | 55 | `qa-bb54a4a8-e1a6-441b-ac19-533fb6e3fd45` |
| 11 | `POST /v1/credits/purchases` | 201 | 65 | `qa-6fcc27f5-b86a-4fb5-a572-76f247ee738b` |
| 10 | `POST /v1/credits/purchases` | 200 | 69 | `qa-9802e601-3b2a-4541-960c-8ad437ecb9e9` |
| 14 | `POST /v1/auth/token` | 200 | 11 | `qa-f51174e2-4aaa-4cef-a0f6-a25885fbaadd` |
| 15 | `GET /v1/credits/balance` | 200 | 14 | `qa-11c9fbdf-b69d-416f-983d-40ca2f4f53ae` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-5f8f2942-f3ed-4319-95e9-6ff486b76275` |
| 17 | `POST /v1/auth/token` | 401 | 10 | `qa-dd3df927-c414-40a3-ac51-d13a564bd283` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-91697095-7948-47cc-aa69-88aa9f924ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91697095-7948-47cc-aa69-88aa9f924ba3
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","displayName":"QA c8a449605a21","password":"****","region":"eu"}

--- response: 201 in 428 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-91697095-7948-47cc-aa69-88aa9f924ba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-c8a449605a21
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b553289-ee48-4679-ad03-05628ea524d3","handle":"qa-c8a449605a21","displayName":"QA c8a449605a21","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.819704408Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-60cd1706-19f7-4d57-89bb-71cb1a78e1f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60cd1706-19f7-4d57-89bb-71cb1a78e1f5
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 65 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-60cd1706-19f7-4d57-89bb-71cb1a78e1f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-45158e30-ca57-4b06-8690-02f29144abdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45158e30-ca57-4b06-8690-02f29144abdf
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 74 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-45158e30-ca57-4b06-8690-02f29144abdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-55c3167a-17c0-417e-89d7-63c9f2968c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c3167a-17c0-417e-89d7-63c9f2968c08
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 76 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-55c3167a-17c0-417e-89d7-63c9f2968c08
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-21f2a1f2-b802-4bac-84a5-113570c93659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f2a1f2-b802-4bac-84a5-113570c93659
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 66 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f2a1f2-b802-4bac-84a5-113570c93659
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-961ea538-a76b-4c92-8a9f-e88603ce3d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-961ea538-a76b-4c92-8a9f-e88603ce3d03
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 76 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-961ea538-a76b-4c92-8a9f-e88603ce3d03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8c105e6f-a2f9-4d56-832f-789b1475f928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c105e6f-a2f9-4d56-832f-789b1475f928
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 71 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c105e6f-a2f9-4d56-832f-789b1475f928
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1119ccd6-7268-4016-8de8-db7e919613a0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-1119ccd6-7268-4016-8de8-db7e919613a0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 64 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-1119ccd6-7268-4016-8de8-db7e919613a0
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c0a0a8f9-d9f5-441d-a575-45b1031ef945

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-c0a0a8f9-d9f5-441d-a575-45b1031ef945
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 60 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0a0a8f9-d9f5-441d-a575-45b1031ef945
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0a5bcac8-b268-4bf6-9433-9aa435467ea0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-0a5bcac8-b268-4bf6-9433-9aa435467ea0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a5bcac8-b268-4bf6-9433-9aa435467ea0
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bb54a4a8-e1a6-441b-ac19-533fb6e3fd45

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-bb54a4a8-e1a6-441b-ac19-533fb6e3fd45
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 55 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb54a4a8-e1a6-441b-ac19-533fb6e3fd45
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6fcc27f5-b86a-4fb5-a572-76f247ee738b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-6fcc27f5-b86a-4fb5-a572-76f247ee738b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fcc27f5-b86a-4fb5-a572-76f247ee738b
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9802e601-3b2a-4541-960c-8ad437ecb9e9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a959b76164344010a7d8ad28a4d15715
X-Correlation-Id: qa-9802e601-3b2a-4541-960c-8ad437ecb9e9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9802e601-3b2a-4541-960c-8ad437ecb9e9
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
Location: /v1/credits/purchases/pur_cf833436-8846-441e-ad27-faefa5e54d29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_cf833436-8846-441e-ad27-faefa5e54d29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.457993225Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-f51174e2-4aaa-4cef-a0f6-a25885fbaadd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f51174e2-4aaa-4cef-a0f6-a25885fbaadd
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f51174e2-4aaa-4cef-a0f6-a25885fbaadd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-11c9fbdf-b69d-416f-983d-40ca2f4f53ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11c9fbdf-b69d-416f-983d-40ca2f4f53ae
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-11c9fbdf-b69d-416f-983d-40ca2f4f53ae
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_7b553289-ee48-4679-ad03-05628ea524d3"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f8f2942-f3ed-4319-95e9-6ff486b76275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f8f2942-f3ed-4319-95e9-6ff486b76275
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f8f2942-f3ed-4319-95e9-6ff486b76275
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

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-dd3df927-c414-40a3-ac51-d13a564bd283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3df927-c414-40a3-ac51-d13a564bd283
Content-Type: application/json

--- request body ---
{"handle":"qa-c8a449605a21","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd3df927-c414-40a3-ac51-d13a564bd283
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd3df927-c414-40a3-ac51-d13a564bd283"}
```
