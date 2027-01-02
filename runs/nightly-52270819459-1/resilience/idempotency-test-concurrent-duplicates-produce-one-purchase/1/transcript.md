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
| 1 | `POST /v1/accounts` | 201 | 338 | `qa-a053dd93-6c32-4c3c-b62d-d560f81e0ef4` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-8a4f690c-0588-4521-8416-1b85d19856cb` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-1f7f98ca-6363-4551-afd1-d9787fcc1471` |
| 5 | `POST /v1/auth/token` | 200 | 56 | `qa-09db12dc-4679-40ba-a860-942472bb7087` |
| 6 | `POST /v1/auth/token` | 200 | 56 | `qa-18325802-5904-4f6c-a3be-8a2340a383aa` |
| 7 | `POST /v1/auth/token` | 200 | 55 | `qa-2be4aa88-0562-4efc-ae50-911f89c32abe` |
| 4 | `POST /v1/auth/token` | 200 | 67 | `qa-702bd768-d0c0-48cf-bfab-a5146605b7e3` |
| 12 | `POST /v1/credits/purchases` | 200 | 51 | `qa-d9746598-c6bd-4e51-80de-cec3e0ef45eb` |
| 13 | `POST /v1/credits/purchases` | 200 | 50 | `qa-8390ddf9-3e8e-4d53-86fa-d5ee4de98e9d` |
| 8 | `POST /v1/credits/purchases` | 200 | 69 | `qa-e0b50414-02c2-4846-86ae-397c852dd4c9` |
| 10 | `POST /v1/credits/purchases` | 200 | 63 | `qa-8a2021f5-feb4-443c-beb8-16a10792ebc5` |
| 9 | `POST /v1/credits/purchases` | 200 | 69 | `qa-1c9a8499-43e7-48d7-a013-500f3144407c` |
| 11 | `POST /v1/credits/purchases` | 201 | 60 | `qa-27d390e3-de64-4625-9511-ba0afbd67ed7` |
| 14 | `POST /v1/auth/token` | 200 | 9 | `qa-05194850-a35a-4547-86fb-429cd9436dc4` |
| 15 | `GET /v1/credits/balance` | 200 | 12 | `qa-0711489f-2bab-4241-83b6-3a4515b22ad6` |
| 16 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f6fc5cf9-dfd7-47b7-96ec-637f8867160d` |
| 17 | `POST /v1/auth/token` | 401 | 7 | `qa-50043af2-ae61-4ba3-8ff3-8b17c3a550e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a053dd93-6c32-4c3c-b62d-d560f81e0ef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a053dd93-6c32-4c3c-b62d-d560f81e0ef4
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","displayName":"QA 3ace65524067","password":"****","region":"eu"}

--- response: 201 in 338 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-a053dd93-6c32-4c3c-b62d-d560f81e0ef4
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
Location: /v1/accounts/qa-3ace65524067
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71","handle":"qa-3ace65524067","displayName":"QA 3ace65524067","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.070531237Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8a4f690c-0588-4521-8416-1b85d19856cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a4f690c-0588-4521-8416-1b85d19856cb
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a4f690c-0588-4521-8416-1b85d19856cb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1f7f98ca-6363-4551-afd1-d9787fcc1471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f7f98ca-6363-4551-afd1-d9787fcc1471
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f7f98ca-6363-4551-afd1-d9787fcc1471
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-09db12dc-4679-40ba-a860-942472bb7087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09db12dc-4679-40ba-a860-942472bb7087
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-09db12dc-4679-40ba-a860-942472bb7087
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-18325802-5904-4f6c-a3be-8a2340a383aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18325802-5904-4f6c-a3be-8a2340a383aa
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-18325802-5904-4f6c-a3be-8a2340a383aa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-2be4aa88-0562-4efc-ae50-911f89c32abe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2be4aa88-0562-4efc-ae50-911f89c32abe
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-2be4aa88-0562-4efc-ae50-911f89c32abe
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-702bd768-d0c0-48cf-bfab-a5146605b7e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-702bd768-d0c0-48cf-bfab-a5146605b7e3
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 67 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-702bd768-d0c0-48cf-bfab-a5146605b7e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d9746598-c6bd-4e51-80de-cec3e0ef45eb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-d9746598-c6bd-4e51-80de-cec3e0ef45eb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 51 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9746598-c6bd-4e51-80de-cec3e0ef45eb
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8390ddf9-3e8e-4d53-86fa-d5ee4de98e9d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-8390ddf9-3e8e-4d53-86fa-d5ee4de98e9d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 50 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8390ddf9-3e8e-4d53-86fa-d5ee4de98e9d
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e0b50414-02c2-4846-86ae-397c852dd4c9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-e0b50414-02c2-4846-86ae-397c852dd4c9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0b50414-02c2-4846-86ae-397c852dd4c9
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8a2021f5-feb4-443c-beb8-16a10792ebc5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-8a2021f5-feb4-443c-beb8-16a10792ebc5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 63 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a2021f5-feb4-443c-beb8-16a10792ebc5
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1c9a8499-43e7-48d7-a013-500f3144407c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-1c9a8499-43e7-48d7-a013-500f3144407c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c9a8499-43e7-48d7-a013-500f3144407c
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-27d390e3-de64-4625-9511-ba0afbd67ed7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a81111898008415283227865b85b44bd
X-Correlation-Id: qa-27d390e3-de64-4625-9511-ba0afbd67ed7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 60 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d390e3-de64-4625-9511-ba0afbd67ed7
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
Location: /v1/credits/purchases/pur_c73ed638-35b4-4ea8-afdd-de0c0456278f
Content-Length: 144

{"id":"pur_c73ed638-35b4-4ea8-afdd-de0c0456278f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.606379330Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-05194850-a35a-4547-86fb-429cd9436dc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05194850-a35a-4547-86fb-429cd9436dc4
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-05194850-a35a-4547-86fb-429cd9436dc4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-0711489f-2bab-4241-83b6-3a4515b22ad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0711489f-2bab-4241-83b6-3a4515b22ad6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-0711489f-2bab-4241-83b6-3a4515b22ad6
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

{"balance":15,"currency":"credits","accountId":"acc_9ff96355-72aa-4c72-bbc6-93082c048f71"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6fc5cf9-dfd7-47b7-96ec-637f8867160d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6fc5cf9-dfd7-47b7-96ec-637f8867160d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6fc5cf9-dfd7-47b7-96ec-637f8867160d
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
correlation: qa-50043af2-ae61-4ba3-8ff3-8b17c3a550e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50043af2-ae61-4ba3-8ff3-8b17c3a550e1
Content-Type: application/json

--- request body ---
{"handle":"qa-3ace65524067","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50043af2-ae61-4ba3-8ff3-8b17c3a550e1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50043af2-ae61-4ba3-8ff3-8b17c3a550e1"}
```
