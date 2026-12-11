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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-5e6492f2-00c8-4ee4-91cf-f915ec24694c` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-db14de58-bdbf-4a2c-8208-64f6c84f26b8` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-d07d5291-5665-496d-b8c8-1ad2640f5a6a` |
| 4 | `POST /v1/credits/purchases` | 201 | 15 | `qa-450e6728-71eb-4a3b-bc8b-8ad35976cd57` |
| 5 | `POST /v1/credits/purchases` | 201 | 28 | `qa-00228ef3-deac-4033-aa01-56dd49258cf2` |
| 6 | `POST /v1/conversations` | 201 | 9 | `qa-dce07ee7-dbdd-4237-b5b9-0a1961e2fcc3` |
| 7 | `GET /v1/credits/ledger` | 200 | 16 | `qa-a4e6fdf5-18dd-43ae-80b9-31b5ef23c2d2` |
| 8 | `GET /v1/credits/balance` | 200 | 18 | `qa-0bfae7ab-0402-43e4-8232-dcb2ff98f45c` |
| 9 | `POST /v1/auth/token` | 200 | 26 | `qa-f69d651d-b8f1-4f38-84b3-e09860c11303` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-98803a0c-c118-494f-b532-b6b6840622e5` |
| 11 | `POST /v1/auth/token` | 401 | 15 | `qa-759e0a12-c815-44be-ba52-fd580d59b3ed` |
| 12 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-7e2a3066-96cf-43a2-b056-f732ada818fe` |
| 13 | `POST /v1/auth/token` | 401 | 10 | `qa-5d24bfd3-f9d6-49cc-9d12-140da159892e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5e6492f2-00c8-4ee4-91cf-f915ec24694c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6492f2-00c8-4ee4-91cf-f915ec24694c
Content-Type: application/json

--- request body ---
{"handle":"qa-a9ba3e99ac11","displayName":"QA a9ba3e99ac11","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6492f2-00c8-4ee4-91cf-f915ec24694c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-a9ba3e99ac11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94850178-0d01-49c6-9673-6fe56d362cb9","handle":"qa-a9ba3e99ac11","displayName":"QA a9ba3e99ac11","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.172680530Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-db14de58-bdbf-4a2c-8208-64f6c84f26b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db14de58-bdbf-4a2c-8208-64f6c84f26b8
Content-Type: application/json

--- request body ---
{"handle":"qa-32be0f8ad72d","displayName":"QA 32be0f8ad72d","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-db14de58-bdbf-4a2c-8208-64f6c84f26b8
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
Location: /v1/accounts/qa-32be0f8ad72d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a402a999-609f-443b-b0d6-bd655fefffd9","handle":"qa-32be0f8ad72d","displayName":"QA 32be0f8ad72d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.219021806Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d07d5291-5665-496d-b8c8-1ad2640f5a6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d07d5291-5665-496d-b8c8-1ad2640f5a6a
Content-Type: application/json

--- request body ---
{"handle":"qa-a9ba3e99ac11","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d07d5291-5665-496d-b8c8-1ad2640f5a6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94850178-0d01-49c6-9673-6fe56d362cb9"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-450e6728-71eb-4a3b-bc8b-8ad35976cd57

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d432a719d61d416aa7d6637ba8b8d372
X-Correlation-Id: qa-450e6728-71eb-4a3b-bc8b-8ad35976cd57
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-450e6728-71eb-4a3b-bc8b-8ad35976cd57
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
Location: /v1/credits/purchases/pur_dc5542d4-97db-4a99-940a-a8520387c73a
Content-Length: 144

{"id":"pur_dc5542d4-97db-4a99-940a-a8520387c73a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:22.344294712Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-00228ef3-deac-4033-aa01-56dd49258cf2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6146081178de432f80524c5b2d2199f4
X-Correlation-Id: qa-00228ef3-deac-4033-aa01-56dd49258cf2
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-00228ef3-deac-4033-aa01-56dd49258cf2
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
Location: /v1/credits/purchases/pur_f73a8fae-3f58-4c90-8085-1d0d0b777420
Content-Length: 144

{"id":"pur_f73a8fae-3f58-4c90-8085-1d0d0b777420","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-08T13:25:22.396921394Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-dce07ee7-dbdd-4237-b5b9-0a1961e2fcc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dce07ee7-dbdd-4237-b5b9-0a1961e2fcc3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-32be0f8ad72d","subject":"Paid message","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dce07ee7-dbdd-4237-b5b9-0a1961e2fcc3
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
Location: /v1/conversations/cnv_d6052b5a-c3ae-4818-ab06-dd33584d4c45
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_d6052b5a-c3ae-4818-ab06-dd33584d4c45","subject":"Paid message","status":"open","region":"eu","participants":["qa-a9ba3e99ac11","qa-32be0f8ad72d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:22.416976678Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a4e6fdf5-18dd-43ae-80b9-31b5ef23c2d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4e6fdf5-18dd-43ae-80b9-31b5ef23c2d2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4e6fdf5-18dd-43ae-80b9-31b5ef23c2d2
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

{"items":[{"id":"led_b910b0b7-88f3-4669-8f79-5561066cf2fc","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:22.172690549Z"},{"id":"led_21fc3b3c-cb97-4841-8963-f946ddd47738","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_dc5542d4-97db-4a99-940a-a8520387c73a","createdAt":"2026-12-08T13:25:22.344294712Z"},{"id":"led_2a764c83-e0ed-4873-9412-ef72e99c739d","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_f73a8fae-3f58-4c90-8085-1d0d0b777420","createdAt":"2026-12-08T13:25:22.396921394Z"},{"id":"led_cbe96a4b-0e29-43a5-b020-51b590081489","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_d6052b5a-c3ae-4818-ab06-dd33584d4c45","createdAt":"2026-12-08T13:25:22.416951741Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-0bfae7ab-0402-43e4-8232-dcb2ff98f45c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bfae7ab-0402-43e4-8232-dcb2ff98f45c
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bfae7ab-0402-43e4-8232-dcb2ff98f45c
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

{"balance":64,"currency":"credits","accountId":"acc_94850178-0d01-49c6-9673-6fe56d362cb9"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f69d651d-b8f1-4f38-84b3-e09860c11303

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f69d651d-b8f1-4f38-84b3-e09860c11303
Content-Type: application/json

--- request body ---
{"handle":"qa-32be0f8ad72d","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f69d651d-b8f1-4f38-84b3-e09860c11303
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a402a999-609f-443b-b0d6-bd655fefffd9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98803a0c-c118-494f-b532-b6b6840622e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98803a0c-c118-494f-b532-b6b6840622e5
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98803a0c-c118-494f-b532-b6b6840622e5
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
correlation: qa-759e0a12-c815-44be-ba52-fd580d59b3ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-759e0a12-c815-44be-ba52-fd580d59b3ed
Content-Type: application/json

--- request body ---
{"handle":"qa-32be0f8ad72d","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-759e0a12-c815-44be-ba52-fd580d59b3ed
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-759e0a12-c815-44be-ba52-fd580d59b3ed"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e2a3066-96cf-43a2-b056-f732ada818fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e2a3066-96cf-43a2-b056-f732ada818fe
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e2a3066-96cf-43a2-b056-f732ada818fe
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
correlation: qa-5d24bfd3-f9d6-49cc-9d12-140da159892e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d24bfd3-f9d6-49cc-9d12-140da159892e
Content-Type: application/json

--- request body ---
{"handle":"qa-a9ba3e99ac11","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d24bfd3-f9d6-49cc-9d12-140da159892e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d24bfd3-f9d6-49cc-9d12-140da159892e"}
```
