# Transcript: With no credits left, a message is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#sendingWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-a58dbd28-1d63-45e1-bc6a-106cc63b4ddb` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-6092bd8e-0c2e-4bb8-88a8-9ff4d0de2c60` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-a23681c4-ee41-48fa-b144-d776be0fba43` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-64dd73b9-5d9c-4d3f-b33f-ee0483191fe8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-3ccc5137-7078-44d3-88ec-29a6e2c9e7b1` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-e4487880-86ee-4677-b366-ef45b6f6a3a7` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-523762a6-c326-4cc1-8b45-37074b7faee0` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-dbc80f1b-a6e3-4148-8a6f-b68c3bb2d1d3` |
| 9 | `GET /v1/credits/balance` | 200 | 6 | `qa-84806b39-4d8b-42af-89db-85d07901f6f4` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 13 | `qa-93deed79-946d-4f89-98ea-142c3b46eba9` |
| 11 | `GET /v1/credits/ledger` | 200 | 28 | `qa-24ad9a67-e586-4877-87e2-e3399db3d491` |
| 12 | `POST /v1/auth/token` | 200 | 17 | `qa-38b49c85-5a51-4629-b27e-2bc2bb4eaa8b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-145dfb6d-fa96-4b70-baef-c0443498fd98` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-9e25e791-fafd-459f-a10c-4e245ac995b6` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0d56eb87-9792-4eec-9d98-55d863b66074` |
| 16 | `POST /v1/auth/token` | 401 | 16 | `qa-e1e448ac-afee-4acc-9e71-c4e8d98a6d61` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a58dbd28-1d63-45e1-bc6a-106cc63b4ddb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58dbd28-1d63-45e1-bc6a-106cc63b4ddb
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a6e733a37a","displayName":"QA a5a6e733a37a","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a58dbd28-1d63-45e1-bc6a-106cc63b4ddb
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
Location: /v1/accounts/qa-a5a6e733a37a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b363a30e-d632-4acf-9ed1-fa519c0fcac1","handle":"qa-a5a6e733a37a","displayName":"QA a5a6e733a37a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.933419118Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6092bd8e-0c2e-4bb8-88a8-9ff4d0de2c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6092bd8e-0c2e-4bb8-88a8-9ff4d0de2c60
Content-Type: application/json

--- request body ---
{"handle":"qa-746f20905127","displayName":"QA 746f20905127","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6092bd8e-0c2e-4bb8-88a8-9ff4d0de2c60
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
Location: /v1/accounts/qa-746f20905127
X-Served-Region: eu
Content-Length: 181

{"id":"acc_799960cc-1359-41ee-846c-8887738b1b84","handle":"qa-746f20905127","displayName":"QA 746f20905127","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.983972860Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a23681c4-ee41-48fa-b144-d776be0fba43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a23681c4-ee41-48fa-b144-d776be0fba43
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a6e733a37a","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a23681c4-ee41-48fa-b144-d776be0fba43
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b363a30e-d632-4acf-9ed1-fa519c0fcac1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-64dd73b9-5d9c-4d3f-b33f-ee0483191fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64dd73b9-5d9c-4d3f-b33f-ee0483191fe8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-746f20905127","subject":"Many messages","message":"1"}

--- response: 201 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-64dd73b9-5d9c-4d3f-b33f-ee0483191fe8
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
Location: /v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","subject":"Many messages","status":"open","region":"eu","participants":["qa-a5a6e733a37a","qa-746f20905127"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.064905900Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages
correlation: qa-3ccc5137-7078-44d3-88ec-29a6e2c9e7b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ccc5137-7078-44d3-88ec-29a6e2c9e7b1
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ccc5137-7078-44d3-88ec-29a6e2c9e7b1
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
Content-Length: 192

{"id":"msg_bfb61fc6-1dc4-459d-a558-bc3553356f96","conversationId":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","sender":"qa-a5a6e733a37a","body":"2","createdAt":"2026-12-04T03:19:52.088561741Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages
correlation: qa-e4487880-86ee-4677-b366-ef45b6f6a3a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4487880-86ee-4677-b366-ef45b6f6a3a7
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4487880-86ee-4677-b366-ef45b6f6a3a7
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
Content-Length: 192

{"id":"msg_3d3e1caf-ccf8-45bb-9487-73f6c3ee32a1","conversationId":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","sender":"qa-a5a6e733a37a","body":"3","createdAt":"2026-12-04T03:19:52.113928527Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages
correlation: qa-523762a6-c326-4cc1-8b45-37074b7faee0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-523762a6-c326-4cc1-8b45-37074b7faee0
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-523762a6-c326-4cc1-8b45-37074b7faee0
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
Content-Length: 192

{"id":"msg_b23ddffe-29d9-468c-9e46-de530604f128","conversationId":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","sender":"qa-a5a6e733a37a","body":"4","createdAt":"2026-12-04T03:19:52.128874891Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages
correlation: qa-dbc80f1b-a6e3-4148-8a6f-b68c3bb2d1d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbc80f1b-a6e3-4148-8a6f-b68c3bb2d1d3
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbc80f1b-a6e3-4148-8a6f-b68c3bb2d1d3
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
Content-Length: 192

{"id":"msg_822547a1-36de-409c-93d7-0063866cb364","conversationId":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","sender":"qa-a5a6e733a37a","body":"5","createdAt":"2026-12-04T03:19:52.143038340Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-84806b39-4d8b-42af-89db-85d07901f6f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84806b39-4d8b-42af-89db-85d07901f6f4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-84806b39-4d8b-42af-89db-85d07901f6f4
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
Content-Length: 89

{"balance":0,"currency":"credits","accountId":"acc_b363a30e-d632-4acf-9ed1-fa519c0fcac1"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages
correlation: qa-93deed79-946d-4f89-98ea-142c3b46eba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93deed79-946d-4f89-98ea-142c3b46eba9
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93deed79-946d-4f89-98ea-142c3b46eba9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 320

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173/messages","correlationId":"qa-93deed79-946d-4f89-98ea-142c3b46eba9"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-24ad9a67-e586-4877-87e2-e3399db3d491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24ad9a67-e586-4877-87e2-e3399db3d491
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-24ad9a67-e586-4877-87e2-e3399db3d491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_47d65ab1-1922-4f62-86da-c1640c1f13c5","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:51.933437202Z"},{"id":"led_2cb4f9fc-9c2a-4972-bf07-5d047007b605","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_5f1e07b5-743e-4577-ad3b-ee28b6232173","createdAt":"2026-12-04T03:19:52.064867087Z"},{"id":"led_9cbbe7e7-8cd0-44b7-a58a-9ed415e64978","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_bfb61fc6-1dc4-459d-a558-bc3553356f96","createdAt":"2026-12-04T03:19:52.088519813Z"},{"id":"led_40ee4b7c-6799-49f6-b371-b03d0b00e0f4","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_3d3e1caf-ccf8-45bb-9487-73f6c3ee32a1","createdAt":"2026-12-04T03:19:52.113884213Z"},{"id":"led_40566be6-a77c-4e72-9605-13eb8c684eec","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_b23ddffe-29d9-468c-9e46-de530604f128","createdAt":"2026-12-04T03:19:52.128828084Z"},{"id":"led_dba64ff9-92ed-4c63-860a-984386f17221","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_822547a1-36de-409c-93d7-0063866cb364","createdAt":"2026-12-04T03:19:52.142991572Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-38b49c85-5a51-4629-b27e-2bc2bb4eaa8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38b49c85-5a51-4629-b27e-2bc2bb4eaa8b
Content-Type: application/json

--- request body ---
{"handle":"qa-746f20905127","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-38b49c85-5a51-4629-b27e-2bc2bb4eaa8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_799960cc-1359-41ee-846c-8887738b1b84"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-145dfb6d-fa96-4b70-baef-c0443498fd98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145dfb6d-fa96-4b70-baef-c0443498fd98
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-145dfb6d-fa96-4b70-baef-c0443498fd98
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-9e25e791-fafd-459f-a10c-4e245ac995b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e25e791-fafd-459f-a10c-4e245ac995b6
Content-Type: application/json

--- request body ---
{"handle":"qa-746f20905127","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e25e791-fafd-459f-a10c-4e245ac995b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e25e791-fafd-459f-a10c-4e245ac995b6"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d56eb87-9792-4eec-9d98-55d863b66074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d56eb87-9792-4eec-9d98-55d863b66074
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d56eb87-9792-4eec-9d98-55d863b66074
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-e1e448ac-afee-4acc-9e71-c4e8d98a6d61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e448ac-afee-4acc-9e71-c4e8d98a6d61
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a6e733a37a","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1e448ac-afee-4acc-9e71-c4e8d98a6d61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1e448ac-afee-4acc-9e71-c4e8d98a6d61"}
```
