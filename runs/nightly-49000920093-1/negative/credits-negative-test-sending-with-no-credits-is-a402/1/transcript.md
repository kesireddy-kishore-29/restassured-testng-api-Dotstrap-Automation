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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-1e2683c3-29b4-4221-8322-cbd97ddbbaa7` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-a954cde1-1c1e-48c7-a456-085150fea13d` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-c29ed2bf-1fd0-4aec-a28f-574a75edb1dd` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-9b57b488-3e9c-4a76-8c4d-eca5295f000c` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-aa61a5af-cd0f-4c95-9d9e-9ca12cfd7d4c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-82ca2007-7acb-4eaa-858a-dc88e47db4a4` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-d79acec1-44ab-47c1-a618-91205cedf1ce` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-09e2c89c-2c33-4d94-bcc1-291b2fa5454a` |
| 9 | `GET /v1/credits/balance` | 200 | 5 | `qa-0d683ce3-b27b-4083-93e3-aa58428f4a1a` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 8 | `qa-4c97696a-e4bd-4ab2-bfa6-e2153345b81f` |
| 11 | `GET /v1/credits/ledger` | 200 | 20 | `qa-8ca85088-3e42-408a-a5a1-4bbeb368e3d4` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-fb423d13-9a6a-47ad-8f40-9aa4451e6938` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-39917843-b958-4b46-9376-a2eacd0050dd` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-5388a65a-d30b-4c73-82e8-9b8b1e072332` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-66427dbb-ff95-4cc3-83ba-bd12cdff0dc3` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-cc42831a-69a4-4d12-933d-06f4de0e4ddb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1e2683c3-29b4-4221-8322-cbd97ddbbaa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e2683c3-29b4-4221-8322-cbd97ddbbaa7
Content-Type: application/json

--- request body ---
{"handle":"qa-6b36b61a0d86","displayName":"QA 6b36b61a0d86","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e2683c3-29b4-4221-8322-cbd97ddbbaa7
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
Location: /v1/accounts/qa-6b36b61a0d86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bfe9bada-460e-405a-ada4-54c33d57731a","handle":"qa-6b36b61a0d86","displayName":"QA 6b36b61a0d86","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.326278619Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a954cde1-1c1e-48c7-a456-085150fea13d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a954cde1-1c1e-48c7-a456-085150fea13d
Content-Type: application/json

--- request body ---
{"handle":"qa-25ad07e791bf","displayName":"QA 25ad07e791bf","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a954cde1-1c1e-48c7-a456-085150fea13d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-25ad07e791bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75c10895-0d8a-4906-a14d-8d141c7cfe46","handle":"qa-25ad07e791bf","displayName":"QA 25ad07e791bf","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.375771743Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c29ed2bf-1fd0-4aec-a28f-574a75edb1dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c29ed2bf-1fd0-4aec-a28f-574a75edb1dd
Content-Type: application/json

--- request body ---
{"handle":"qa-6b36b61a0d86","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c29ed2bf-1fd0-4aec-a28f-574a75edb1dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfe9bada-460e-405a-ada4-54c33d57731a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9b57b488-3e9c-4a76-8c4d-eca5295f000c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b57b488-3e9c-4a76-8c4d-eca5295f000c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-25ad07e791bf","subject":"Many messages","message":"1"}

--- response: 201 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b57b488-3e9c-4a76-8c4d-eca5295f000c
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
Location: /v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","subject":"Many messages","status":"open","region":"eu","participants":["qa-6b36b61a0d86","qa-25ad07e791bf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:13.421765130Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages
correlation: qa-aa61a5af-cd0f-4c95-9d9e-9ca12cfd7d4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa61a5af-cd0f-4c95-9d9e-9ca12cfd7d4c
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa61a5af-cd0f-4c95-9d9e-9ca12cfd7d4c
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

{"id":"msg_f1afdb9d-a90d-4e53-8884-5f07198c762c","conversationId":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","sender":"qa-6b36b61a0d86","body":"2","createdAt":"2026-12-12T17:00:13.437901610Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages
correlation: qa-82ca2007-7acb-4eaa-858a-dc88e47db4a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82ca2007-7acb-4eaa-858a-dc88e47db4a4
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-82ca2007-7acb-4eaa-858a-dc88e47db4a4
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

{"id":"msg_05fdae60-620b-43b0-af99-50b000969045","conversationId":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","sender":"qa-6b36b61a0d86","body":"3","createdAt":"2026-12-12T17:00:13.466134965Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages
correlation: qa-d79acec1-44ab-47c1-a618-91205cedf1ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d79acec1-44ab-47c1-a618-91205cedf1ce
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d79acec1-44ab-47c1-a618-91205cedf1ce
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

{"id":"msg_4b51f09e-2a19-40ea-91f3-9574d23fea04","conversationId":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","sender":"qa-6b36b61a0d86","body":"4","createdAt":"2026-12-12T17:00:13.488617071Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages
correlation: qa-09e2c89c-2c33-4d94-bcc1-291b2fa5454a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e2c89c-2c33-4d94-bcc1-291b2fa5454a
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-09e2c89c-2c33-4d94-bcc1-291b2fa5454a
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

{"id":"msg_1156c550-2fc5-4602-9385-698ef02a97fc","conversationId":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","sender":"qa-6b36b61a0d86","body":"5","createdAt":"2026-12-12T17:00:13.509916689Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-0d683ce3-b27b-4083-93e3-aa58428f4a1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d683ce3-b27b-4083-93e3-aa58428f4a1a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d683ce3-b27b-4083-93e3-aa58428f4a1a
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

{"balance":0,"currency":"credits","accountId":"acc_bfe9bada-460e-405a-ada4-54c33d57731a"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages
correlation: qa-4c97696a-e4bd-4ab2-bfa6-e2153345b81f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c97696a-e4bd-4ab2-bfa6-e2153345b81f
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c97696a-e4bd-4ab2-bfa6-e2153345b81f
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_a0b11af0-666e-44a6-b97a-3c25326330b4/messages","correlationId":"qa-4c97696a-e4bd-4ab2-bfa6-e2153345b81f"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8ca85088-3e42-408a-a5a1-4bbeb368e3d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca85088-3e42-408a-a5a1-4bbeb368e3d4
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ca85088-3e42-408a-a5a1-4bbeb368e3d4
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

{"items":[{"id":"led_6231aa6a-483d-4878-8775-8dc27c51d016","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:13.326297286Z"},{"id":"led_d45abf86-add9-480e-ae32-080acc38ceaa","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_a0b11af0-666e-44a6-b97a-3c25326330b4","createdAt":"2026-12-12T17:00:13.421728787Z"},{"id":"led_9dd03be2-3f67-4662-aff0-2f0a1e202106","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_f1afdb9d-a90d-4e53-8884-5f07198c762c","createdAt":"2026-12-12T17:00:13.437870024Z"},{"id":"led_e535d9b3-2114-4baf-93c6-5edde7934b85","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_05fdae60-620b-43b0-af99-50b000969045","createdAt":"2026-12-12T17:00:13.466106673Z"},{"id":"led_f0fc0551-050c-4ff9-9ecf-22bbd140857a","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_4b51f09e-2a19-40ea-91f3-9574d23fea04","createdAt":"2026-12-12T17:00:13.488574128Z"},{"id":"led_28b33504-485c-408e-aa55-de6329292488","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_1156c550-2fc5-4602-9385-698ef02a97fc","createdAt":"2026-12-12T17:00:13.509883470Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-fb423d13-9a6a-47ad-8f40-9aa4451e6938

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb423d13-9a6a-47ad-8f40-9aa4451e6938
Content-Type: application/json

--- request body ---
{"handle":"qa-25ad07e791bf","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb423d13-9a6a-47ad-8f40-9aa4451e6938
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75c10895-0d8a-4906-a14d-8d141c7cfe46"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39917843-b958-4b46-9376-a2eacd0050dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39917843-b958-4b46-9376-a2eacd0050dd
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39917843-b958-4b46-9376-a2eacd0050dd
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
correlation: qa-5388a65a-d30b-4c73-82e8-9b8b1e072332

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5388a65a-d30b-4c73-82e8-9b8b1e072332
Content-Type: application/json

--- request body ---
{"handle":"qa-25ad07e791bf","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5388a65a-d30b-4c73-82e8-9b8b1e072332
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5388a65a-d30b-4c73-82e8-9b8b1e072332"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66427dbb-ff95-4cc3-83ba-bd12cdff0dc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66427dbb-ff95-4cc3-83ba-bd12cdff0dc3
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66427dbb-ff95-4cc3-83ba-bd12cdff0dc3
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
correlation: qa-cc42831a-69a4-4d12-933d-06f4de0e4ddb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc42831a-69a4-4d12-933d-06f4de0e4ddb
Content-Type: application/json

--- request body ---
{"handle":"qa-6b36b61a0d86","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc42831a-69a4-4d12-933d-06f4de0e4ddb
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc42831a-69a4-4d12-933d-06f4de0e4ddb"}
```
