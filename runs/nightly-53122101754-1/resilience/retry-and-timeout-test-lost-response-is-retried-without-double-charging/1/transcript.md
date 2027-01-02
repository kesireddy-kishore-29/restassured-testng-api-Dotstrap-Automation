# Transcript: A lost response is retried with the same key and the purchase is charged once

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#lostResponseIsRetriedWithoutDoubleCharging` |
| Features | FEAT-RES-01, FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-3c9ce5f4-73d6-4ffc-9532-112764baf5f1` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-d1b33b31-38a7-42c4-9268-95dd5b3b5ede` |
| 3 | `POST /v1/credits/purchases` | 503 | 6 | `qa-169947ca-3de9-42ce-854a-478d34453842` |
| 4 | `POST /v1/credits/purchases` | 200 | 11 | `qa-79a18eb9-8a5f-480d-bc21-0e97575278ca` |
| 5 | `GET /v1/credits/ledger` | 200 | 28 | `qa-75770a06-ca73-42bf-8692-7cf8d1bd9c9d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-4e18a57e-f0e9-4704-8e7f-d22240187032` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-07071768-0cfa-4fe7-a180-ff81305e20a7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c9ce5f4-73d6-4ffc-9532-112764baf5f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c9ce5f4-73d6-4ffc-9532-112764baf5f1
Content-Type: application/json

--- request body ---
{"handle":"qa-00cab7f2d58b","displayName":"QA 00cab7f2d58b","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c9ce5f4-73d6-4ffc-9532-112764baf5f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-00cab7f2d58b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be236f64-23dc-4d22-8ecd-b994c0a97bdd","handle":"qa-00cab7f2d58b","displayName":"QA 00cab7f2d58b","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.188633384Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d1b33b31-38a7-42c4-9268-95dd5b3b5ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1b33b31-38a7-42c4-9268-95dd5b3b5ede
Content-Type: application/json

--- request body ---
{"handle":"qa-00cab7f2d58b","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1b33b31-38a7-42c4-9268-95dd5b3b5ede
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be236f64-23dc-4d22-8ecd-b994c0a97bdd"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-169947ca-3de9-42ce-854a-478d34453842

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c0a270b6f5b24085b105af498030493b
X-Fault-Key: 39a4c700-45fc-4b30-9fe5-aa5acafa4976
X-Fault: drop-response
X-Correlation-Id: qa-169947ca-3de9-42ce-854a-478d34453842
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-169947ca-3de9-42ce-854a-478d34453842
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
Location: /v1/credits/purchases/pur_ef3d7508-d77d-4615-8746-0d83620fd23a
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-169947ca-3de9-42ce-854a-478d34453842"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-79a18eb9-8a5f-480d-bc21-0e97575278ca

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c0a270b6f5b24085b105af498030493b
X-Fault-Key: 39a4c700-45fc-4b30-9fe5-aa5acafa4976
X-Fault: drop-response
X-Correlation-Id: qa-79a18eb9-8a5f-480d-bc21-0e97575278ca
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a18eb9-8a5f-480d-bc21-0e97575278ca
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
Location: /v1/credits/purchases/pur_ef3d7508-d77d-4615-8746-0d83620fd23a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ef3d7508-d77d-4615-8746-0d83620fd23a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:09.241216168Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-75770a06-ca73-42bf-8692-7cf8d1bd9c9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75770a06-ca73-42bf-8692-7cf8d1bd9c9d
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-75770a06-ca73-42bf-8692-7cf8d1bd9c9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 398

{"items":[{"id":"led_85e53bb5-6682-41aa-b9de-c6d70383d08a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:09.188647979Z"},{"id":"led_046ea570-5aad-453a-8a0f-8ec548f18df2","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_ef3d7508-d77d-4615-8746-0d83620fd23a","createdAt":"2027-01-01T09:55:09.241216168Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e18a57e-f0e9-4704-8e7f-d22240187032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e18a57e-f0e9-4704-8e7f-d22240187032
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e18a57e-f0e9-4704-8e7f-d22240187032
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-07071768-0cfa-4fe7-a180-ff81305e20a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07071768-0cfa-4fe7-a180-ff81305e20a7
Content-Type: application/json

--- request body ---
{"handle":"qa-00cab7f2d58b","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07071768-0cfa-4fe7-a180-ff81305e20a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07071768-0cfa-4fe7-a180-ff81305e20a7"}
```
