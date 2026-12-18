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
| 1 | `POST /v1/accounts` | 201 | 454 | `qa-56ef5fa2-017f-4f77-98d1-1e47968ff824` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-183a47da-442d-475a-944d-1865d18895eb` |
| 4 | `POST /v1/auth/token` | 200 | 47 | `qa-e5312fd6-d9ef-4b8b-a4aa-0804b31a8d07` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-7ed0291d-4618-4ba5-8363-2ee9710777dc` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-12a38d7a-70f8-493b-9658-f9fd26424bae` |
| 7 | `POST /v1/auth/token` | 200 | 60 | `qa-7acc3038-9e29-4924-a410-42c539cd2a19` |
| 5 | `POST /v1/auth/token` | 200 | 73 | `qa-b7ace646-3a10-4c03-b332-7229d7bbf88f` |
| 9 | `POST /v1/credits/purchases` | 200 | 59 | `qa-23728718-a108-41cb-91ff-398e18f88c78` |
| 12 | `POST /v1/credits/purchases` | 200 | 56 | `qa-ece7f803-6ba4-453c-b827-201bbd42d0ea` |
| 8 | `POST /v1/credits/purchases` | 201 | 69 | `qa-a50b2ac4-7530-47a0-bd64-dc8d8dcd1c92` |
| 13 | `POST /v1/credits/purchases` | 200 | 48 | `qa-db37f7b3-82f5-4bda-a75f-ab1a926f8404` |
| 11 | `POST /v1/credits/purchases` | 200 | 61 | `qa-8a1e8d38-94ed-4a36-b7c3-b09c68b8548b` |
| 10 | `POST /v1/credits/purchases` | 200 | 69 | `qa-22bd3e84-7ecb-4afe-93ed-ff7ad50a045f` |
| 14 | `POST /v1/auth/token` | 200 | 25 | `qa-2da45026-0161-485e-86fb-475a3207c1ae` |
| 15 | `GET /v1/credits/balance` | 200 | 14 | `qa-51835dfd-9bdc-4b8c-b25c-a13cebf11807` |
| 16 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a31cd832-3e3d-4568-804f-acbcff470936` |
| 17 | `POST /v1/auth/token` | 401 | 30 | `qa-cc81a9be-d2e5-4876-a3fa-654e967e0d73` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-56ef5fa2-017f-4f77-98d1-1e47968ff824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ef5fa2-017f-4f77-98d1-1e47968ff824
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","displayName":"QA dfc32709ffa2","password":"****","region":"eu"}

--- response: 201 in 454 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ef5fa2-017f-4f77-98d1-1e47968ff824
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-dfc32709ffa2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d","handle":"qa-dfc32709ffa2","displayName":"QA dfc32709ffa2","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.227048565Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-183a47da-442d-475a-944d-1865d18895eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-183a47da-442d-475a-944d-1865d18895eb
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 48 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-183a47da-442d-475a-944d-1865d18895eb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e5312fd6-d9ef-4b8b-a4aa-0804b31a8d07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5312fd6-d9ef-4b8b-a4aa-0804b31a8d07
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5312fd6-d9ef-4b8b-a4aa-0804b31a8d07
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7ed0291d-4618-4ba5-8363-2ee9710777dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed0291d-4618-4ba5-8363-2ee9710777dc
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed0291d-4618-4ba5-8363-2ee9710777dc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-12a38d7a-70f8-493b-9658-f9fd26424bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12a38d7a-70f8-493b-9658-f9fd26424bae
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 64 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-12a38d7a-70f8-493b-9658-f9fd26424bae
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7acc3038-9e29-4924-a410-42c539cd2a19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7acc3038-9e29-4924-a410-42c539cd2a19
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 60 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7acc3038-9e29-4924-a410-42c539cd2a19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b7ace646-3a10-4c03-b332-7229d7bbf88f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7ace646-3a10-4c03-b332-7229d7bbf88f
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 73 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7ace646-3a10-4c03-b332-7229d7bbf88f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-23728718-a108-41cb-91ff-398e18f88c78

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-23728718-a108-41cb-91ff-398e18f88c78
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 59 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-23728718-a108-41cb-91ff-398e18f88c78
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ece7f803-6ba4-453c-b827-201bbd42d0ea

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-ece7f803-6ba4-453c-b827-201bbd42d0ea
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 56 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ece7f803-6ba4-453c-b827-201bbd42d0ea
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a50b2ac4-7530-47a0-bd64-dc8d8dcd1c92

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-a50b2ac4-7530-47a0-bd64-dc8d8dcd1c92
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 69 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a50b2ac4-7530-47a0-bd64-dc8d8dcd1c92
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-db37f7b3-82f5-4bda-a75f-ab1a926f8404

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-db37f7b3-82f5-4bda-a75f-ab1a926f8404
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 48 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-db37f7b3-82f5-4bda-a75f-ab1a926f8404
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8a1e8d38-94ed-4a36-b7c3-b09c68b8548b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-8a1e8d38-94ed-4a36-b7c3-b09c68b8548b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 61 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a1e8d38-94ed-4a36-b7c3-b09c68b8548b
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-22bd3e84-7ecb-4afe-93ed-ff7ad50a045f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c1ce1ac27e0349c397109354a6f7ad08
X-Correlation-Id: qa-22bd3e84-7ecb-4afe-93ed-ff7ad50a045f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-22bd3e84-7ecb-4afe-93ed-ff7ad50a045f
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
Location: /v1/credits/purchases/pur_54f18304-02b3-443d-bf66-731d6ac5815e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54f18304-02b3-443d-bf66-731d6ac5815e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.863427043Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-2da45026-0161-485e-86fb-475a3207c1ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2da45026-0161-485e-86fb-475a3207c1ae
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-2da45026-0161-485e-86fb-475a3207c1ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-51835dfd-9bdc-4b8c-b25c-a13cebf11807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51835dfd-9bdc-4b8c-b25c-a13cebf11807
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-51835dfd-9bdc-4b8c-b25c-a13cebf11807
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

{"balance":15,"currency":"credits","accountId":"acc_f609e10f-16b8-4a7a-b6d2-7139ad77a70d"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a31cd832-3e3d-4568-804f-acbcff470936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a31cd832-3e3d-4568-804f-acbcff470936
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a31cd832-3e3d-4568-804f-acbcff470936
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
correlation: qa-cc81a9be-d2e5-4876-a3fa-654e967e0d73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc81a9be-d2e5-4876-a3fa-654e967e0d73
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc32709ffa2","password":"****"}

--- response: 401 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc81a9be-d2e5-4876-a3fa-654e967e0d73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc81a9be-d2e5-4876-a3fa-654e967e0d73"}
```
