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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-70c5ebac-04dc-48ea-8201-d8c3811caa11` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-2860d16c-cac2-49ee-95b4-09569b939738` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-e519dfc1-aded-4250-9ff8-e23187252bbf` |
| 4 | `POST /v1/credits/purchases` | 201 | 7 | `qa-dc280dd1-aa98-4c9d-95f5-8d0c06fd3a21` |
| 5 | `POST /v1/credits/purchases` | 201 | 11 | `qa-268ebedd-3cf7-4ef2-9362-d15144eaa1df` |
| 6 | `POST /v1/conversations` | 201 | 15 | `qa-64cddd56-371b-42ac-8306-690f46d7213c` |
| 7 | `GET /v1/credits/ledger` | 200 | 9 | `qa-31632c3c-3434-494f-b4f1-5be7ffb72444` |
| 8 | `GET /v1/credits/balance` | 200 | 15 | `qa-2312731f-87dd-4275-9923-5a74196b1075` |
| 9 | `POST /v1/auth/token` | 200 | 14 | `qa-9b7a2012-80e0-4983-9de1-c862a2ad5177` |
| 10 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-02b764e6-ca2f-4374-8278-bc5de483fc56` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-8cd47b1e-185a-48ee-bdc8-38e31d373a82` |
| 12 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-97476585-1268-4ce3-b07b-c10b3e0de361` |
| 13 | `POST /v1/auth/token` | 401 | 10 | `qa-b1056324-1406-43e6-b945-33612d431e5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70c5ebac-04dc-48ea-8201-d8c3811caa11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c5ebac-04dc-48ea-8201-d8c3811caa11
Content-Type: application/json

--- request body ---
{"handle":"qa-80d9d39e1c8c","displayName":"QA 80d9d39e1c8c","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-70c5ebac-04dc-48ea-8201-d8c3811caa11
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
Location: /v1/accounts/qa-80d9d39e1c8c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_001a9400-93cf-4542-bd78-bf251857d02e","handle":"qa-80d9d39e1c8c","displayName":"QA 80d9d39e1c8c","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.906429243Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2860d16c-cac2-49ee-95b4-09569b939738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2860d16c-cac2-49ee-95b4-09569b939738
Content-Type: application/json

--- request body ---
{"handle":"qa-3b75fb0ef0b0","displayName":"QA 3b75fb0ef0b0","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2860d16c-cac2-49ee-95b4-09569b939738
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-3b75fb0ef0b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b93f7a8-29e5-43b6-8a4a-4639bf253f09","handle":"qa-3b75fb0ef0b0","displayName":"QA 3b75fb0ef0b0","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.964943798Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e519dfc1-aded-4250-9ff8-e23187252bbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e519dfc1-aded-4250-9ff8-e23187252bbf
Content-Type: application/json

--- request body ---
{"handle":"qa-80d9d39e1c8c","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e519dfc1-aded-4250-9ff8-e23187252bbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_001a9400-93cf-4542-bd78-bf251857d02e"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dc280dd1-aa98-4c9d-95f5-8d0c06fd3a21

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c2fffba4e78649f28598f68905d54bfa
X-Correlation-Id: qa-dc280dd1-aa98-4c9d-95f5-8d0c06fd3a21
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc280dd1-aa98-4c9d-95f5-8d0c06fd3a21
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
Location: /v1/credits/purchases/pur_f8e8ecc2-a653-4b58-9945-9546912e78cf
Content-Length: 144

{"id":"pur_f8e8ecc2-a653-4b58-9945-9546912e78cf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:28.007069698Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-268ebedd-3cf7-4ef2-9362-d15144eaa1df

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b27b49d3d3b943d29d87ec2034fd91b3
X-Correlation-Id: qa-268ebedd-3cf7-4ef2-9362-d15144eaa1df
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-268ebedd-3cf7-4ef2-9362-d15144eaa1df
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
Location: /v1/credits/purchases/pur_162bad5d-2f36-43d3-9b95-bae96599e5b8
Content-Length: 144

{"id":"pur_162bad5d-2f36-43d3-9b95-bae96599e5b8","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-14T17:40:28.028091980Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-64cddd56-371b-42ac-8306-690f46d7213c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64cddd56-371b-42ac-8306-690f46d7213c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b75fb0ef0b0","subject":"Paid message","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-64cddd56-371b-42ac-8306-690f46d7213c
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
Location: /v1/conversations/cnv_948178a6-01a6-4746-905c-4212b78bd7bf
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_948178a6-01a6-4746-905c-4212b78bd7bf","subject":"Paid message","status":"open","region":"eu","participants":["qa-80d9d39e1c8c","qa-3b75fb0ef0b0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:28.060034846Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-31632c3c-3434-494f-b4f1-5be7ffb72444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31632c3c-3434-494f-b4f1-5be7ffb72444
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-31632c3c-3434-494f-b4f1-5be7ffb72444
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

{"items":[{"id":"led_ca750c50-1efd-47c4-910f-5e89a3590ee3","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:27.906440611Z"},{"id":"led_7f945b02-8a69-4703-a5d3-6b99d5e29936","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_f8e8ecc2-a653-4b58-9945-9546912e78cf","createdAt":"2026-12-14T17:40:28.007069698Z"},{"id":"led_4d3d05bf-c8bd-4d0f-8885-7d94e5748eff","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_162bad5d-2f36-43d3-9b95-bae96599e5b8","createdAt":"2026-12-14T17:40:28.028091980Z"},{"id":"led_b0b43b30-4c74-4f70-a19b-ee2484b496dd","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_948178a6-01a6-4746-905c-4212b78bd7bf","createdAt":"2026-12-14T17:40:28.059992542Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-2312731f-87dd-4275-9923-5a74196b1075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2312731f-87dd-4275-9923-5a74196b1075
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2312731f-87dd-4275-9923-5a74196b1075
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

{"balance":64,"currency":"credits","accountId":"acc_001a9400-93cf-4542-bd78-bf251857d02e"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9b7a2012-80e0-4983-9de1-c862a2ad5177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b7a2012-80e0-4983-9de1-c862a2ad5177
Content-Type: application/json

--- request body ---
{"handle":"qa-3b75fb0ef0b0","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b7a2012-80e0-4983-9de1-c862a2ad5177
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b93f7a8-29e5-43b6-8a4a-4639bf253f09"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02b764e6-ca2f-4374-8278-bc5de483fc56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b764e6-ca2f-4374-8278-bc5de483fc56
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02b764e6-ca2f-4374-8278-bc5de483fc56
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
correlation: qa-8cd47b1e-185a-48ee-bdc8-38e31d373a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd47b1e-185a-48ee-bdc8-38e31d373a82
Content-Type: application/json

--- request body ---
{"handle":"qa-3b75fb0ef0b0","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8cd47b1e-185a-48ee-bdc8-38e31d373a82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8cd47b1e-185a-48ee-bdc8-38e31d373a82"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97476585-1268-4ce3-b07b-c10b3e0de361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97476585-1268-4ce3-b07b-c10b3e0de361
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97476585-1268-4ce3-b07b-c10b3e0de361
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
correlation: qa-b1056324-1406-43e6-b945-33612d431e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1056324-1406-43e6-b945-33612d431e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-80d9d39e1c8c","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1056324-1406-43e6-b945-33612d431e5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1056324-1406-43e6-b945-33612d431e5e"}
```
