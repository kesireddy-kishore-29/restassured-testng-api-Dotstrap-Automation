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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-127cd4ac-aa60-466f-beae-64b1c31edc29` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-6bc532c6-da73-4911-ad79-8cfed7791721` |
| 3 | `POST /v1/credits/purchases` | 503 | 14 | `qa-052e625f-24b7-4421-aabf-bb351f4207bf` |
| 4 | `POST /v1/credits/purchases` | 200 | 6 | `qa-04dfcf3d-88c7-4379-b001-45fd88c08efb` |
| 5 | `GET /v1/credits/ledger` | 200 | 22 | `qa-05c4d505-84df-495b-8044-6747f9067b90` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-c7c14c9a-13b9-427c-ad94-c05eec4af58a` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-e22e0275-4331-4d22-b309-fa8ef9a67e90` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-127cd4ac-aa60-466f-beae-64b1c31edc29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-127cd4ac-aa60-466f-beae-64b1c31edc29
Content-Type: application/json

--- request body ---
{"handle":"qa-deecf8caec18","displayName":"QA deecf8caec18","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-127cd4ac-aa60-466f-beae-64b1c31edc29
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
Location: /v1/accounts/qa-deecf8caec18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e104c4b-93ac-4e87-ac45-343df649ae62","handle":"qa-deecf8caec18","displayName":"QA deecf8caec18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:18.636754419Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6bc532c6-da73-4911-ad79-8cfed7791721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bc532c6-da73-4911-ad79-8cfed7791721
Content-Type: application/json

--- request body ---
{"handle":"qa-deecf8caec18","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bc532c6-da73-4911-ad79-8cfed7791721
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e104c4b-93ac-4e87-ac45-343df649ae62"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-052e625f-24b7-4421-aabf-bb351f4207bf

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-f467411069354a42ae3d080a0eacee68
X-Fault-Key: 3f3e6e40-5e9f-486f-bb57-a2216c3a9c94
X-Correlation-Id: qa-052e625f-24b7-4421-aabf-bb351f4207bf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-052e625f-24b7-4421-aabf-bb351f4207bf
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
Location: /v1/credits/purchases/pur_017d7f3f-5042-410b-b713-53a56a046777
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-052e625f-24b7-4421-aabf-bb351f4207bf"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-04dfcf3d-88c7-4379-b001-45fd88c08efb

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-f467411069354a42ae3d080a0eacee68
X-Fault-Key: 3f3e6e40-5e9f-486f-bb57-a2216c3a9c94
X-Correlation-Id: qa-04dfcf3d-88c7-4379-b001-45fd88c08efb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-04dfcf3d-88c7-4379-b001-45fd88c08efb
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
Location: /v1/credits/purchases/pur_017d7f3f-5042-410b-b713-53a56a046777
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_017d7f3f-5042-410b-b713-53a56a046777","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.699540355Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-05c4d505-84df-495b-8044-6747f9067b90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c4d505-84df-495b-8044-6747f9067b90
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-05c4d505-84df-495b-8044-6747f9067b90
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

{"items":[{"id":"led_5bdd6f4b-24af-4d10-b9f6-5dfc3a893d3d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:18.636768571Z"},{"id":"led_eb5f83f6-1bc3-4cf0-9d85-6a0d512ef0d0","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_017d7f3f-5042-410b-b713-53a56a046777","createdAt":"2026-12-08T13:25:18.699540355Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7c14c9a-13b9-427c-ad94-c05eec4af58a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7c14c9a-13b9-427c-ad94-c05eec4af58a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7c14c9a-13b9-427c-ad94-c05eec4af58a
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
correlation: qa-e22e0275-4331-4d22-b309-fa8ef9a67e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e22e0275-4331-4d22-b309-fa8ef9a67e90
Content-Type: application/json

--- request body ---
{"handle":"qa-deecf8caec18","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e22e0275-4331-4d22-b309-fa8ef9a67e90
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e22e0275-4331-4d22-b309-fa8ef9a67e90"}
```
