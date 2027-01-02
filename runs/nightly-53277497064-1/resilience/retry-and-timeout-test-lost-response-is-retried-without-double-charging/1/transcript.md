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
| 1 | `POST /v1/accounts` | 201 | 344 | `qa-939b380b-b82b-4754-b172-2e1d540ef3f4` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-487a8f5e-32bc-4253-92fe-a5772b791677` |
| 3 | `POST /v1/credits/purchases` | 503 | 87 | `qa-4c8608ea-1e0b-4bc0-9c96-c472728175c7` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-f507a540-9684-4ed3-8539-24a023aaf970` |
| 5 | `GET /v1/credits/ledger` | 200 | 12 | `qa-8e8a9e25-4c16-422f-9881-0d6dc319f5ef` |
| 6 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-d5f38572-7834-44b7-a275-6b4dd1927f31` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-80e091b8-58a9-45b0-b91e-b2eb7c5494af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-939b380b-b82b-4754-b172-2e1d540ef3f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939b380b-b82b-4754-b172-2e1d540ef3f4
Content-Type: application/json

--- request body ---
{"handle":"qa-78edc46fe3e1","displayName":"QA 78edc46fe3e1","password":"****","region":"eu"}

--- response: 201 in 344 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-939b380b-b82b-4754-b172-2e1d540ef3f4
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
Location: /v1/accounts/qa-78edc46fe3e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7875715f-19af-48f3-a10b-054116b861e8","handle":"qa-78edc46fe3e1","displayName":"QA 78edc46fe3e1","region":"eu","role":"user","createdAt":"2027-01-02T09:19:46.286535847Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-487a8f5e-32bc-4253-92fe-a5772b791677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-487a8f5e-32bc-4253-92fe-a5772b791677
Content-Type: application/json

--- request body ---
{"handle":"qa-78edc46fe3e1","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-487a8f5e-32bc-4253-92fe-a5772b791677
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7875715f-19af-48f3-a10b-054116b861e8"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4c8608ea-1e0b-4bc0-9c96-c472728175c7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6d6d306978694138a40aae541086d5b8
X-Fault-Key: 931326a6-b995-4378-bede-6156212851fc
X-Fault: drop-response
X-Correlation-Id: qa-4c8608ea-1e0b-4bc0-9c96-c472728175c7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 87 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-4c8608ea-1e0b-4bc0-9c96-c472728175c7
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
Location: /v1/credits/purchases/pur_0013da31-8440-41c8-97e1-a562a295bf1b
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-4c8608ea-1e0b-4bc0-9c96-c472728175c7"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f507a540-9684-4ed3-8539-24a023aaf970

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6d6d306978694138a40aae541086d5b8
X-Fault-Key: 931326a6-b995-4378-bede-6156212851fc
X-Fault: drop-response
X-Correlation-Id: qa-f507a540-9684-4ed3-8539-24a023aaf970
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f507a540-9684-4ed3-8539-24a023aaf970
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
Location: /v1/credits/purchases/pur_0013da31-8440-41c8-97e1-a562a295bf1b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_0013da31-8440-41c8-97e1-a562a295bf1b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.830392583Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8e8a9e25-4c16-422f-9881-0d6dc319f5ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e8a9e25-4c16-422f-9881-0d6dc319f5ef
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e8a9e25-4c16-422f-9881-0d6dc319f5ef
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

{"items":[{"id":"led_19fbde79-9249-4ff4-9bdb-0ca0a253872e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:19:46.286712084Z"},{"id":"led_75314667-9e15-4ba0-acaa-64cebfb1c810","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_0013da31-8440-41c8-97e1-a562a295bf1b","createdAt":"2027-01-02T09:19:46.830392583Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5f38572-7834-44b7-a275-6b4dd1927f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5f38572-7834-44b7-a275-6b4dd1927f31
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5f38572-7834-44b7-a275-6b4dd1927f31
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
correlation: qa-80e091b8-58a9-45b0-b91e-b2eb7c5494af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e091b8-58a9-45b0-b91e-b2eb7c5494af
Content-Type: application/json

--- request body ---
{"handle":"qa-78edc46fe3e1","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80e091b8-58a9-45b0-b91e-b2eb7c5494af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80e091b8-58a9-45b0-b91e-b2eb7c5494af"}
```
