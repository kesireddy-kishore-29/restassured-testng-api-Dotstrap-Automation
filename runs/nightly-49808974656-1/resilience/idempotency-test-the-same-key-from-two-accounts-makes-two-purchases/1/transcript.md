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
| 1 | `POST /v1/accounts` | 201 | 422 | `qa-11980239-66da-4748-8b14-2abe0441f3bb` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-ba70ed7a-bd35-4b1b-baec-cccd37457991` |
| 3 | `POST /v1/auth/token` | 200 | 126 | `qa-cd6c20eb-cbc8-4c95-823c-86fa2d159ce7` |
| 4 | `POST /v1/credits/purchases` | 201 | 11 | `qa-7f86d168-c4e2-421a-a4c8-e304c2bb1e4f` |
| 5 | `POST /v1/auth/token` | 200 | 60 | `qa-584195e8-dd5c-4209-8165-68c573c2af0d` |
| 6 | `POST /v1/credits/purchases` | 201 | 11 | `qa-48c6058a-20b3-45ad-9bde-baa037171432` |
| 7 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-d90fa0ea-a406-4431-a21e-e167b8854a24` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-063d2598-4238-4228-8f27-b1d117538ca5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d57039d4-b419-42f3-9cb7-96d35d791618` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-05415c2c-3f8e-41f5-992a-48ee013a3009` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-11980239-66da-4748-8b14-2abe0441f3bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11980239-66da-4748-8b14-2abe0441f3bb
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1c50d85bba","displayName":"QA dc1c50d85bba","password":"****","region":"eu"}

--- response: 201 in 422 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-11980239-66da-4748-8b14-2abe0441f3bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-dc1c50d85bba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab0adead-45b6-47f5-94fe-14f9d06c951c","handle":"qa-dc1c50d85bba","displayName":"QA dc1c50d85bba","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.305581222Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ba70ed7a-bd35-4b1b-baec-cccd37457991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba70ed7a-bd35-4b1b-baec-cccd37457991
Content-Type: application/json

--- request body ---
{"handle":"qa-8819cd15f3bf","displayName":"QA 8819cd15f3bf","password":"****","region":"us"}

--- response: 201 in 63 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba70ed7a-bd35-4b1b-baec-cccd37457991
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
Location: /v1/accounts/qa-8819cd15f3bf
X-Served-Region: us
Content-Length: 181

{"id":"acc_acd30af9-45c3-4c53-b307-a45501dfff76","handle":"qa-8819cd15f3bf","displayName":"QA 8819cd15f3bf","region":"us","role":"user","createdAt":"2026-12-16T13:34:40.765034543Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cd6c20eb-cbc8-4c95-823c-86fa2d159ce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd6c20eb-cbc8-4c95-823c-86fa2d159ce7
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1c50d85bba","password":"****"}

--- response: 200 in 126 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd6c20eb-cbc8-4c95-823c-86fa2d159ce7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab0adead-45b6-47f5-94fe-14f9d06c951c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7f86d168-c4e2-421a-a4c8-e304c2bb1e4f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-528593d6a1cd46dd9f98ebc8540675ef
X-Correlation-Id: qa-7f86d168-c4e2-421a-a4c8-e304c2bb1e4f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f86d168-c4e2-421a-a4c8-e304c2bb1e4f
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
Location: /v1/credits/purchases/pur_617c2426-f11f-4edf-9c63-fe5af67db5c0
Content-Length: 144

{"id":"pur_617c2426-f11f-4edf-9c63-fe5af67db5c0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.989012855Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-584195e8-dd5c-4209-8165-68c573c2af0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584195e8-dd5c-4209-8165-68c573c2af0d
Content-Type: application/json

--- request body ---
{"handle":"qa-8819cd15f3bf","password":"****"}

--- response: 200 in 60 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-584195e8-dd5c-4209-8165-68c573c2af0d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acd30af9-45c3-4c53-b307-a45501dfff76"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-48c6058a-20b3-45ad-9bde-baa037171432

--- request headers ---
Accept: application/json
Idempotency-Key: qa-528593d6a1cd46dd9f98ebc8540675ef
X-Correlation-Id: qa-48c6058a-20b3-45ad-9bde-baa037171432
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-48c6058a-20b3-45ad-9bde-baa037171432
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
Location: /v1/credits/purchases/pur_5608793a-7dc3-49ff-809b-60d5661d677a
Content-Length: 144

{"id":"pur_5608793a-7dc3-49ff-809b-60d5661d677a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:41.094802709Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d90fa0ea-a406-4431-a21e-e167b8854a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d90fa0ea-a406-4431-a21e-e167b8854a24
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d90fa0ea-a406-4431-a21e-e167b8854a24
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
correlation: qa-063d2598-4238-4228-8f27-b1d117538ca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063d2598-4238-4228-8f27-b1d117538ca5
Content-Type: application/json

--- request body ---
{"handle":"qa-8819cd15f3bf","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-063d2598-4238-4228-8f27-b1d117538ca5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-063d2598-4238-4228-8f27-b1d117538ca5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d57039d4-b419-42f3-9cb7-96d35d791618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d57039d4-b419-42f3-9cb7-96d35d791618
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d57039d4-b419-42f3-9cb7-96d35d791618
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
correlation: qa-05415c2c-3f8e-41f5-992a-48ee013a3009

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05415c2c-3f8e-41f5-992a-48ee013a3009
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1c50d85bba","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05415c2c-3f8e-41f5-992a-48ee013a3009
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05415c2c-3f8e-41f5-992a-48ee013a3009"}
```
