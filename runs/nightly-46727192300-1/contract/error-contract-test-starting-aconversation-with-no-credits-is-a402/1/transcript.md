# Transcript: With no credits left, starting a conversation is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#startingAConversationWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-17ad35a6-e01f-4584-9104-b0426a6a7fcf` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-79f78a75-e67a-481b-a20f-92d6e1534463` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-6f9f1057-a765-4a00-9215-856ebc45c1d4` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-9b1b5d48-4588-4a50-8aa4-703b7e2eb339` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-5d6da1d0-51dc-48b4-9d5e-cdf32299f283` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 37 | `qa-27aaf060-5970-4dc3-9ca0-3447b8634591` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-023ac3fb-4e08-46f0-a6d6-0029d6591dd6` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-c58c625e-5449-4ed8-8699-2bd68859591a` |
| 9 | `GET /v1/credits/balance` | 200 | 16 | `qa-0675f37d-52c7-4da2-9756-6976a5eed3a2` |
| 10 | `POST /v1/conversations` | 402 | 11 | `qa-470e2015-9f36-4077-9ca3-b542b60610b6` |
| 11 | `GET /v1/credits/ledger` | 200 | 19 | `qa-80e1ad9e-7097-4736-b027-3c2899c0d861` |
| 12 | `POST /v1/auth/token` | 200 | 33 | `qa-dd9240c5-edaa-46a3-aa5c-8aa70dcb491c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-40a2bf6a-45dd-4217-b536-1084badde054` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-9be2a498-cda3-4c4d-9fd4-0f5e27960e6b` |
| 15 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-22875cb5-feda-4ce1-ac07-ccd6b13ec6a1` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-7483a5f3-4910-470f-bffb-fdf0198a3505` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-17ad35a6-e01f-4584-9104-b0426a6a7fcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ad35a6-e01f-4584-9104-b0426a6a7fcf
Content-Type: application/json

--- request body ---
{"handle":"qa-da3a6cdf3232","displayName":"QA da3a6cdf3232","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-17ad35a6-e01f-4584-9104-b0426a6a7fcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 6
Location: /v1/accounts/qa-da3a6cdf3232
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a6c6dec-29d6-46fd-9aba-37b62ae00557","handle":"qa-da3a6cdf3232","displayName":"QA da3a6cdf3232","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.804372840Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-79f78a75-e67a-481b-a20f-92d6e1534463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79f78a75-e67a-481b-a20f-92d6e1534463
Content-Type: application/json

--- request body ---
{"handle":"qa-8c1a98cf3c00","displayName":"QA 8c1a98cf3c00","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-79f78a75-e67a-481b-a20f-92d6e1534463
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 6
Location: /v1/accounts/qa-8c1a98cf3c00
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93e9e5de-0c16-45ca-8d54-e2a0af0d607b","handle":"qa-8c1a98cf3c00","displayName":"QA 8c1a98cf3c00","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.855517416Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6f9f1057-a765-4a00-9215-856ebc45c1d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f9f1057-a765-4a00-9215-856ebc45c1d4
Content-Type: application/json

--- request body ---
{"handle":"qa-da3a6cdf3232","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f9f1057-a765-4a00-9215-856ebc45c1d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a6c6dec-29d6-46fd-9aba-37b62ae00557"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9b1b5d48-4588-4a50-8aa4-703b7e2eb339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1b5d48-4588-4a50-8aa4-703b7e2eb339
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8c1a98cf3c00","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1b5d48-4588-4a50-8aa4-703b7e2eb339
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
Location: /v1/conversations/cnv_5a59bd69-ff44-49bc-96d9-724acb13934b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","subject":"Error contract","status":"open","region":"eu","participants":["qa-da3a6cdf3232","qa-8c1a98cf3c00"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.965262752Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5a59bd69-ff44-49bc-96d9-724acb13934b/messages
correlation: qa-5d6da1d0-51dc-48b4-9d5e-cdf32299f283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d6da1d0-51dc-48b4-9d5e-cdf32299f283
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d6da1d0-51dc-48b4-9d5e-cdf32299f283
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

{"id":"msg_454c6f8a-5b5b-407c-95af-b66e6010e4ee","conversationId":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","sender":"qa-da3a6cdf3232","body":"2","createdAt":"2026-12-01T19:31:42.997701032Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_5a59bd69-ff44-49bc-96d9-724acb13934b/messages
correlation: qa-27aaf060-5970-4dc3-9ca0-3447b8634591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27aaf060-5970-4dc3-9ca0-3447b8634591
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-27aaf060-5970-4dc3-9ca0-3447b8634591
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

{"id":"msg_aa57ec20-dc45-4877-8284-f99fecaecdd3","conversationId":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","sender":"qa-da3a6cdf3232","body":"3","createdAt":"2026-12-01T19:31:43.045267434Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5a59bd69-ff44-49bc-96d9-724acb13934b/messages
correlation: qa-023ac3fb-4e08-46f0-a6d6-0029d6591dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-023ac3fb-4e08-46f0-a6d6-0029d6591dd6
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-023ac3fb-4e08-46f0-a6d6-0029d6591dd6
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

{"id":"msg_eee27955-86a5-4c35-bba4-f7c928e33f5f","conversationId":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","sender":"qa-da3a6cdf3232","body":"4","createdAt":"2026-12-01T19:31:43.083293847Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_5a59bd69-ff44-49bc-96d9-724acb13934b/messages
correlation: qa-c58c625e-5449-4ed8-8699-2bd68859591a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58c625e-5449-4ed8-8699-2bd68859591a
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c58c625e-5449-4ed8-8699-2bd68859591a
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

{"id":"msg_d2f3fa2b-8453-4d1f-b6e2-359e4a7123e4","conversationId":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","sender":"qa-da3a6cdf3232","body":"5","createdAt":"2026-12-01T19:31:43.101110796Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-0675f37d-52c7-4da2-9756-6976a5eed3a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0675f37d-52c7-4da2-9756-6976a5eed3a2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-0675f37d-52c7-4da2-9756-6976a5eed3a2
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

{"balance":0,"currency":"credits","accountId":"acc_6a6c6dec-29d6-46fd-9aba-37b62ae00557"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-470e2015-9f36-4077-9ca3-b542b60610b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-470e2015-9f36-4077-9ca3-b542b60610b6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8c1a98cf3c00","subject":"One more","message":"Hi"}

--- response: 402 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-470e2015-9f36-4077-9ca3-b542b60610b6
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
Content-Length: 270

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-470e2015-9f36-4077-9ca3-b542b60610b6"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-80e1ad9e-7097-4736-b027-3c2899c0d861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e1ad9e-7097-4736-b027-3c2899c0d861
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-80e1ad9e-7097-4736-b027-3c2899c0d861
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

{"items":[{"id":"led_05e36ac0-9b43-4e56-82df-dcd8953d7fa6","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:42.804385203Z"},{"id":"led_6ba30c06-c8b4-4bf2-b9ee-668e03d74a52","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_5a59bd69-ff44-49bc-96d9-724acb13934b","createdAt":"2026-12-01T19:31:42.965237755Z"},{"id":"led_1cc5b8b6-96b3-4303-b4a1-a8d914259288","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_454c6f8a-5b5b-407c-95af-b66e6010e4ee","createdAt":"2026-12-01T19:31:42.997693819Z"},{"id":"led_851f079f-da9d-46e1-a046-a169ad9d1955","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_aa57ec20-dc45-4877-8284-f99fecaecdd3","createdAt":"2026-12-01T19:31:43.045261533Z"},{"id":"led_1f0fe1b0-21fe-47c0-b242-f23acc340b40","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_eee27955-86a5-4c35-bba4-f7c928e33f5f","createdAt":"2026-12-01T19:31:43.083285511Z"},{"id":"led_de541a31-f48d-418e-8303-cf87534ea895","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_d2f3fa2b-8453-4d1f-b6e2-359e4a7123e4","createdAt":"2026-12-01T19:31:43.101102079Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-dd9240c5-edaa-46a3-aa5c-8aa70dcb491c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd9240c5-edaa-46a3-aa5c-8aa70dcb491c
Content-Type: application/json

--- request body ---
{"handle":"qa-8c1a98cf3c00","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd9240c5-edaa-46a3-aa5c-8aa70dcb491c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93e9e5de-0c16-45ca-8d54-e2a0af0d607b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40a2bf6a-45dd-4217-b536-1084badde054

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40a2bf6a-45dd-4217-b536-1084badde054
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40a2bf6a-45dd-4217-b536-1084badde054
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
correlation: qa-9be2a498-cda3-4c4d-9fd4-0f5e27960e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be2a498-cda3-4c4d-9fd4-0f5e27960e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-8c1a98cf3c00","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9be2a498-cda3-4c4d-9fd4-0f5e27960e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9be2a498-cda3-4c4d-9fd4-0f5e27960e6b"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22875cb5-feda-4ce1-ac07-ccd6b13ec6a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22875cb5-feda-4ce1-ac07-ccd6b13ec6a1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22875cb5-feda-4ce1-ac07-ccd6b13ec6a1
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
correlation: qa-7483a5f3-4910-470f-bffb-fdf0198a3505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7483a5f3-4910-470f-bffb-fdf0198a3505
Content-Type: application/json

--- request body ---
{"handle":"qa-da3a6cdf3232","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7483a5f3-4910-470f-bffb-fdf0198a3505
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7483a5f3-4910-470f-bffb-fdf0198a3505"}
```
