# Transcript: Grants, purchases and spends sum to the balance

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#historySumsToTheBalance` |
| Features | FEAT-LEDGER-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 339 | `qa-105710c9-d56d-49e9-b4c7-785c58a97136` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-bdd7a187-11d1-4ae7-ad8e-83f0c0bc3bcc` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-95c066b7-550a-4418-91a1-cb73da78c3e1` |
| 4 | `POST /v1/credits/purchases` | 201 | 47 | `qa-95d6c091-80ec-47cd-931b-82b6248e8b03` |
| 5 | `POST /v1/credits/purchases` | 201 | 15 | `qa-280c961c-c53f-4ed2-9414-a6a237211865` |
| 6 | `POST /v1/conversations` | 201 | 24 | `qa-374d0db4-ce78-42b3-8e54-2da04538c8f8` |
| 7 | `GET /v1/credits/ledger` | 200 | 18 | `qa-a5ac23d6-b996-4e42-b161-52da04fbe82c` |
| 8 | `GET /v1/credits/balance` | 200 | 9 | `qa-46dbf940-42d2-4105-b1a1-2387cec2b7d6` |
| 9 | `POST /v1/auth/token` | 200 | 13 | `qa-e234d661-22e0-4e9d-b10c-ddc9eb0b0d00` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c9eca128-f619-4ede-90f6-f65bf011b0d5` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-729e2595-096a-450f-a5ee-ca38ec491d59` |
| 12 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-422b874d-556d-45fe-838e-7ba84df80e7e` |
| 13 | `POST /v1/auth/token` | 401 | 4 | `qa-5cda13b6-df69-4c67-8e10-2ea335aefbad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-105710c9-d56d-49e9-b4c7-785c58a97136

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-105710c9-d56d-49e9-b4c7-785c58a97136
Content-Type: application/json

--- request body ---
{"handle":"qa-077a0931ecef","displayName":"QA 077a0931ecef","password":"****","region":"eu"}

--- response: 201 in 339 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-105710c9-d56d-49e9-b4c7-785c58a97136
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
Location: /v1/accounts/qa-077a0931ecef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_caae20a4-252b-4d69-9f88-8c4a48904df6","handle":"qa-077a0931ecef","displayName":"QA 077a0931ecef","region":"eu","role":"user","createdAt":"2026-12-28T09:57:14.597432308Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bdd7a187-11d1-4ae7-ad8e-83f0c0bc3bcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdd7a187-11d1-4ae7-ad8e-83f0c0bc3bcc
Content-Type: application/json

--- request body ---
{"handle":"qa-798f4b911589","displayName":"QA 798f4b911589","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdd7a187-11d1-4ae7-ad8e-83f0c0bc3bcc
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
Location: /v1/accounts/qa-798f4b911589
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d5eb8f3-b6ba-4c05-b68d-b97da1f7160e","handle":"qa-798f4b911589","displayName":"QA 798f4b911589","region":"eu","role":"user","createdAt":"2026-12-28T09:57:14.890437199Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-95c066b7-550a-4418-91a1-cb73da78c3e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95c066b7-550a-4418-91a1-cb73da78c3e1
Content-Type: application/json

--- request body ---
{"handle":"qa-077a0931ecef","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-95c066b7-550a-4418-91a1-cb73da78c3e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_caae20a4-252b-4d69-9f88-8c4a48904df6"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-95d6c091-80ec-47cd-931b-82b6248e8b03

--- request headers ---
Accept: application/json
Idempotency-Key: qa-64d965f65b8c442b8d67cb555453f2ac
X-Correlation-Id: qa-95d6c091-80ec-47cd-931b-82b6248e8b03
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-95d6c091-80ec-47cd-931b-82b6248e8b03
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
Location: /v1/credits/purchases/pur_6a7a9c26-98c4-48b4-8e09-c7b7333e83cd
Content-Length: 144

{"id":"pur_6a7a9c26-98c4-48b4-8e09-c7b7333e83cd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:15.013452702Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-280c961c-c53f-4ed2-9414-a6a237211865

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1166d4b233cb450188a66710cfad31cc
X-Correlation-Id: qa-280c961c-c53f-4ed2-9414-a6a237211865
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-280c961c-c53f-4ed2-9414-a6a237211865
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
Location: /v1/credits/purchases/pur_838484fc-4a7d-4711-bd90-361c049a8d2e
Content-Length: 144

{"id":"pur_838484fc-4a7d-4711-bd90-361c049a8d2e","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-28T09:57:15.050434814Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-374d0db4-ce78-42b3-8e54-2da04538c8f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-374d0db4-ce78-42b3-8e54-2da04538c8f8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-798f4b911589","subject":"Paid message","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-374d0db4-ce78-42b3-8e54-2da04538c8f8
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
Location: /v1/conversations/cnv_8f6df198-0a9f-4e14-97e8-e345c1b8ab5e
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_8f6df198-0a9f-4e14-97e8-e345c1b8ab5e","subject":"Paid message","status":"open","region":"eu","participants":["qa-077a0931ecef","qa-798f4b911589"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:15.073933710Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a5ac23d6-b996-4e42-b161-52da04fbe82c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5ac23d6-b996-4e42-b161-52da04fbe82c
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5ac23d6-b996-4e42-b161-52da04fbe82c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 791

{"items":[{"id":"led_ca922abf-3f6f-4ab3-9b03-da626eab6b90","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:14.597456844Z"},{"id":"led_fbd27da4-8b54-447c-82ed-02290a31614d","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_6a7a9c26-98c4-48b4-8e09-c7b7333e83cd","createdAt":"2026-12-28T09:57:15.013452702Z"},{"id":"led_39096be0-1d4c-40cc-ac56-332f91336fd9","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_838484fc-4a7d-4711-bd90-361c049a8d2e","createdAt":"2026-12-28T09:57:15.050434814Z"},{"id":"led_5cdd37f9-46bf-46d4-9654-41594308a4a6","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_8f6df198-0a9f-4e14-97e8-e345c1b8ab5e","createdAt":"2026-12-28T09:57:15.073899694Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-46dbf940-42d2-4105-b1a1-2387cec2b7d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46dbf940-42d2-4105-b1a1-2387cec2b7d6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-46dbf940-42d2-4105-b1a1-2387cec2b7d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":64,"currency":"credits","accountId":"acc_caae20a4-252b-4d69-9f88-8c4a48904df6"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e234d661-22e0-4e9d-b10c-ddc9eb0b0d00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e234d661-22e0-4e9d-b10c-ddc9eb0b0d00
Content-Type: application/json

--- request body ---
{"handle":"qa-798f4b911589","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e234d661-22e0-4e9d-b10c-ddc9eb0b0d00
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d5eb8f3-b6ba-4c05-b68d-b97da1f7160e"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c9eca128-f619-4ede-90f6-f65bf011b0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9eca128-f619-4ede-90f6-f65bf011b0d5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c9eca128-f619-4ede-90f6-f65bf011b0d5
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-729e2595-096a-450f-a5ee-ca38ec491d59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-729e2595-096a-450f-a5ee-ca38ec491d59
Content-Type: application/json

--- request body ---
{"handle":"qa-798f4b911589","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-729e2595-096a-450f-a5ee-ca38ec491d59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-729e2595-096a-450f-a5ee-ca38ec491d59"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-422b874d-556d-45fe-838e-7ba84df80e7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-422b874d-556d-45fe-838e-7ba84df80e7e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-422b874d-556d-45fe-838e-7ba84df80e7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-5cda13b6-df69-4c67-8e10-2ea335aefbad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cda13b6-df69-4c67-8e10-2ea335aefbad
Content-Type: application/json

--- request body ---
{"handle":"qa-077a0931ecef","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cda13b6-df69-4c67-8e10-2ea335aefbad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5cda13b6-df69-4c67-8e10-2ea335aefbad"}
```
