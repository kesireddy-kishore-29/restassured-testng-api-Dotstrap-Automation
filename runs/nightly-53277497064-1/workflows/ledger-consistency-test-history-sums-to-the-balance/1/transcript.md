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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-e3aacbe5-abd8-4ebe-9959-8358b171da88` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-ef45eec6-a7fa-401b-a2ab-628e042b49aa` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-cba2295e-86e9-498d-897a-32956808d0fe` |
| 4 | `POST /v1/credits/purchases` | 201 | 7 | `qa-78c9cd4d-64ca-46a2-8e25-533980c7a9d7` |
| 5 | `POST /v1/credits/purchases` | 201 | 15 | `qa-682ae028-0621-4fb4-bd8c-174ce31178c3` |
| 6 | `POST /v1/conversations` | 201 | 20 | `qa-6a2ccddc-156a-42a8-ab74-93e515e20107` |
| 7 | `GET /v1/credits/ledger` | 200 | 7 | `qa-cd5e20aa-13ec-4b99-9ceb-672ee3e70a0f` |
| 8 | `GET /v1/credits/balance` | 200 | 27 | `qa-9f35a759-4a8e-404a-9c34-bb69c13399e7` |
| 9 | `POST /v1/auth/token` | 200 | 27 | `qa-cc5500a8-f45a-4b80-98fb-3bb5f161f990` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5686ea08-9137-4f35-8b5f-caf9cfba0ef6` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-9f915a7f-6ec8-41b7-bcc6-0a1a7d5dde66` |
| 12 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b16fb468-3375-4c3f-aa1d-f000616bb343` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-e5d0a6c4-1a58-424c-8979-448b418f3b6f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3aacbe5-abd8-4ebe-9959-8358b171da88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3aacbe5-abd8-4ebe-9959-8358b171da88
Content-Type: application/json

--- request body ---
{"handle":"qa-31d5804b3670","displayName":"QA 31d5804b3670","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3aacbe5-abd8-4ebe-9959-8358b171da88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-31d5804b3670
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42384d35-bb1b-41c5-928f-d94e9c83eddf","handle":"qa-31d5804b3670","displayName":"QA 31d5804b3670","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.300375015Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ef45eec6-a7fa-401b-a2ab-628e042b49aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef45eec6-a7fa-401b-a2ab-628e042b49aa
Content-Type: application/json

--- request body ---
{"handle":"qa-e3932d72b9db","displayName":"QA e3932d72b9db","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef45eec6-a7fa-401b-a2ab-628e042b49aa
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
Location: /v1/accounts/qa-e3932d72b9db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d030c2e1-37d9-4753-bea1-655902b901bf","handle":"qa-e3932d72b9db","displayName":"QA e3932d72b9db","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.341374327Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cba2295e-86e9-498d-897a-32956808d0fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cba2295e-86e9-498d-897a-32956808d0fe
Content-Type: application/json

--- request body ---
{"handle":"qa-31d5804b3670","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cba2295e-86e9-498d-897a-32956808d0fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42384d35-bb1b-41c5-928f-d94e9c83eddf"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-78c9cd4d-64ca-46a2-8e25-533980c7a9d7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-59aada6868494e8f8d928500ae99c5a7
X-Correlation-Id: qa-78c9cd4d-64ca-46a2-8e25-533980c7a9d7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-78c9cd4d-64ca-46a2-8e25-533980c7a9d7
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
Location: /v1/credits/purchases/pur_41653c00-1c6e-476e-a1f1-0d5d06a63692
Content-Length: 144

{"id":"pur_41653c00-1c6e-476e-a1f1-0d5d06a63692","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:42.409707200Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-682ae028-0621-4fb4-bd8c-174ce31178c3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cf174bbbed484e12888cbc796f01d8a6
X-Correlation-Id: qa-682ae028-0621-4fb4-bd8c-174ce31178c3
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-682ae028-0621-4fb4-bd8c-174ce31178c3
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
Location: /v1/credits/purchases/pur_9b9d7878-e686-4f6e-9e54-d6d46100f88b
Content-Length: 144

{"id":"pur_9b9d7878-e686-4f6e-9e54-d6d46100f88b","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2027-01-02T09:19:42.436653676Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-6a2ccddc-156a-42a8-ab74-93e515e20107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a2ccddc-156a-42a8-ab74-93e515e20107
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3932d72b9db","subject":"Paid message","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a2ccddc-156a-42a8-ab74-93e515e20107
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
Location: /v1/conversations/cnv_751f20ef-deef-4967-9120-1af3b3f2c04d
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_751f20ef-deef-4967-9120-1af3b3f2c04d","subject":"Paid message","status":"open","region":"eu","participants":["qa-31d5804b3670","qa-e3932d72b9db"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:42.475416462Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-cd5e20aa-13ec-4b99-9ceb-672ee3e70a0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5e20aa-13ec-4b99-9ceb-672ee3e70a0f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5e20aa-13ec-4b99-9ceb-672ee3e70a0f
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

{"items":[{"id":"led_6d7d1b35-8018-419b-980b-a9df46b97ac8","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:19:42.300391243Z"},{"id":"led_7d8edaae-b6cc-41d6-8e1a-779f4585ebac","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_41653c00-1c6e-476e-a1f1-0d5d06a63692","createdAt":"2027-01-02T09:19:42.409707200Z"},{"id":"led_31980a81-c176-4417-ac1a-20ce8054fbc0","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_9b9d7878-e686-4f6e-9e54-d6d46100f88b","createdAt":"2027-01-02T09:19:42.436653676Z"},{"id":"led_8a35a8af-982a-491e-9395-744424dbae0a","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_751f20ef-deef-4967-9120-1af3b3f2c04d","createdAt":"2027-01-02T09:19:42.475388936Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-9f35a759-4a8e-404a-9c34-bb69c13399e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f35a759-4a8e-404a-9c34-bb69c13399e7
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f35a759-4a8e-404a-9c34-bb69c13399e7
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

{"balance":64,"currency":"credits","accountId":"acc_42384d35-bb1b-41c5-928f-d94e9c83eddf"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-cc5500a8-f45a-4b80-98fb-3bb5f161f990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5500a8-f45a-4b80-98fb-3bb5f161f990
Content-Type: application/json

--- request body ---
{"handle":"qa-e3932d72b9db","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc5500a8-f45a-4b80-98fb-3bb5f161f990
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d030c2e1-37d9-4753-bea1-655902b901bf"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5686ea08-9137-4f35-8b5f-caf9cfba0ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5686ea08-9137-4f35-8b5f-caf9cfba0ef6
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5686ea08-9137-4f35-8b5f-caf9cfba0ef6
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
correlation: qa-9f915a7f-6ec8-41b7-bcc6-0a1a7d5dde66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f915a7f-6ec8-41b7-bcc6-0a1a7d5dde66
Content-Type: application/json

--- request body ---
{"handle":"qa-e3932d72b9db","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f915a7f-6ec8-41b7-bcc6-0a1a7d5dde66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f915a7f-6ec8-41b7-bcc6-0a1a7d5dde66"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b16fb468-3375-4c3f-aa1d-f000616bb343

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b16fb468-3375-4c3f-aa1d-f000616bb343
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b16fb468-3375-4c3f-aa1d-f000616bb343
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
correlation: qa-e5d0a6c4-1a58-424c-8979-448b418f3b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5d0a6c4-1a58-424c-8979-448b418f3b6f
Content-Type: application/json

--- request body ---
{"handle":"qa-31d5804b3670","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5d0a6c4-1a58-424c-8979-448b418f3b6f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5d0a6c4-1a58-424c-8979-448b418f3b6f"}
```
