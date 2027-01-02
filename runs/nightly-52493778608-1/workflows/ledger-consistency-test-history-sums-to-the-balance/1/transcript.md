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
| 1 | `POST /v1/accounts` | 201 | 565 | `qa-68f2345c-bf2b-4a43-80ac-f0c245a271a8` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-9b65e818-c285-4bb2-b17a-0b7a36e49ca7` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-c148342a-4475-4093-bf7b-f1d6534540e9` |
| 4 | `POST /v1/credits/purchases` | 201 | 26 | `qa-2bb39922-021e-4010-b936-162ae6fab76b` |
| 5 | `POST /v1/credits/purchases` | 201 | 12 | `qa-a49cfa8c-d48c-461f-bc4a-61b0a41f98b8` |
| 6 | `POST /v1/conversations` | 201 | 24 | `qa-57e94c28-17ba-4caa-b8fe-0aeb603f9e43` |
| 7 | `GET /v1/credits/ledger` | 200 | 30 | `qa-2a5fd0ca-f125-4466-9b79-3d7af87b0a57` |
| 8 | `GET /v1/credits/balance` | 200 | 25 | `qa-489744a5-d884-40c6-ac29-86d4e392e503` |
| 9 | `POST /v1/auth/token` | 200 | 27 | `qa-cb47c861-8b7a-4815-bbc8-bc12ed103d53` |
| 10 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-f30cdee9-f1a5-4b17-9cf8-0197d460ce13` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-8d897312-efca-4c7a-957a-166dc4ac721a` |
| 12 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-9a60c327-5b3f-4d92-9b15-e3c7b57a9e83` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-853365c4-7b06-4717-a184-65b349788cfc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68f2345c-bf2b-4a43-80ac-f0c245a271a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68f2345c-bf2b-4a43-80ac-f0c245a271a8
Content-Type: application/json

--- request body ---
{"handle":"qa-7cf285cbd877","displayName":"QA 7cf285cbd877","password":"****","region":"eu"}

--- response: 201 in 565 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-68f2345c-bf2b-4a43-80ac-f0c245a271a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-7cf285cbd877
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f107b403-a65d-4dc6-a3bc-2a636679d032","handle":"qa-7cf285cbd877","displayName":"QA 7cf285cbd877","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.710690633Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9b65e818-c285-4bb2-b17a-0b7a36e49ca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b65e818-c285-4bb2-b17a-0b7a36e49ca7
Content-Type: application/json

--- request body ---
{"handle":"qa-7dbfbabbf245","displayName":"QA 7dbfbabbf245","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b65e818-c285-4bb2-b17a-0b7a36e49ca7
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
Location: /v1/accounts/qa-7dbfbabbf245
X-Served-Region: eu
Content-Length: 181

{"id":"acc_000a6bc2-da27-42e8-9031-9fe69cb4033b","handle":"qa-7dbfbabbf245","displayName":"QA 7dbfbabbf245","region":"eu","role":"user","createdAt":"2026-12-29T09:44:19.133592764Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c148342a-4475-4093-bf7b-f1d6534540e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c148342a-4475-4093-bf7b-f1d6534540e9
Content-Type: application/json

--- request body ---
{"handle":"qa-7cf285cbd877","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c148342a-4475-4093-bf7b-f1d6534540e9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f107b403-a65d-4dc6-a3bc-2a636679d032"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2bb39922-021e-4010-b936-162ae6fab76b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ffc0fb5002344feaa3e066b51bef37fe
X-Correlation-Id: qa-2bb39922-021e-4010-b936-162ae6fab76b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bb39922-021e-4010-b936-162ae6fab76b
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
Location: /v1/credits/purchases/pur_910299d7-bad2-4edd-9def-a4f61fa8979d
Content-Length: 144

{"id":"pur_910299d7-bad2-4edd-9def-a4f61fa8979d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:19.324969430Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a49cfa8c-d48c-461f-bc4a-61b0a41f98b8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-83da681275d14176aeb0afa2b4025197
X-Correlation-Id: qa-a49cfa8c-d48c-461f-bc4a-61b0a41f98b8
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a49cfa8c-d48c-461f-bc4a-61b0a41f98b8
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
Location: /v1/credits/purchases/pur_97a9bd1f-9a8b-4a72-8c1b-0facabfcb41f
Content-Length: 144

{"id":"pur_97a9bd1f-9a8b-4a72-8c1b-0facabfcb41f","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-29T09:44:19.356378462Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-57e94c28-17ba-4caa-b8fe-0aeb603f9e43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e94c28-17ba-4caa-b8fe-0aeb603f9e43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7dbfbabbf245","subject":"Paid message","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e94c28-17ba-4caa-b8fe-0aeb603f9e43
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
Location: /v1/conversations/cnv_c555b7af-eded-42de-bd36-3c285d976929
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_c555b7af-eded-42de-bd36-3c285d976929","subject":"Paid message","status":"open","region":"eu","participants":["qa-7cf285cbd877","qa-7dbfbabbf245"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:19.398364836Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-2a5fd0ca-f125-4466-9b79-3d7af87b0a57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a5fd0ca-f125-4466-9b79-3d7af87b0a57
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a5fd0ca-f125-4466-9b79-3d7af87b0a57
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

{"items":[{"id":"led_47fb9429-6aa3-4095-9681-5b5351ce9469","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:18.710707767Z"},{"id":"led_f8311d97-717e-4b4f-891c-813238ee46e3","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_910299d7-bad2-4edd-9def-a4f61fa8979d","createdAt":"2026-12-29T09:44:19.324969430Z"},{"id":"led_73d0ebc9-65f6-4aa3-b8a7-25c4cce8c2e0","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_97a9bd1f-9a8b-4a72-8c1b-0facabfcb41f","createdAt":"2026-12-29T09:44:19.356378462Z"},{"id":"led_26321038-0f1a-4609-aba0-4629546e8746","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_c555b7af-eded-42de-bd36-3c285d976929","createdAt":"2026-12-29T09:44:19.398338708Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-489744a5-d884-40c6-ac29-86d4e392e503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-489744a5-d884-40c6-ac29-86d4e392e503
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-489744a5-d884-40c6-ac29-86d4e392e503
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

{"balance":64,"currency":"credits","accountId":"acc_f107b403-a65d-4dc6-a3bc-2a636679d032"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-cb47c861-8b7a-4815-bbc8-bc12ed103d53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb47c861-8b7a-4815-bbc8-bc12ed103d53
Content-Type: application/json

--- request body ---
{"handle":"qa-7dbfbabbf245","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb47c861-8b7a-4815-bbc8-bc12ed103d53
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_000a6bc2-da27-42e8-9031-9fe69cb4033b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f30cdee9-f1a5-4b17-9cf8-0197d460ce13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f30cdee9-f1a5-4b17-9cf8-0197d460ce13
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f30cdee9-f1a5-4b17-9cf8-0197d460ce13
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
correlation: qa-8d897312-efca-4c7a-957a-166dc4ac721a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d897312-efca-4c7a-957a-166dc4ac721a
Content-Type: application/json

--- request body ---
{"handle":"qa-7dbfbabbf245","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d897312-efca-4c7a-957a-166dc4ac721a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d897312-efca-4c7a-957a-166dc4ac721a"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a60c327-5b3f-4d92-9b15-e3c7b57a9e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a60c327-5b3f-4d92-9b15-e3c7b57a9e83
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a60c327-5b3f-4d92-9b15-e3c7b57a9e83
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
correlation: qa-853365c4-7b06-4717-a184-65b349788cfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-853365c4-7b06-4717-a184-65b349788cfc
Content-Type: application/json

--- request body ---
{"handle":"qa-7cf285cbd877","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-853365c4-7b06-4717-a184-65b349788cfc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-853365c4-7b06-4717-a184-65b349788cfc"}
```
