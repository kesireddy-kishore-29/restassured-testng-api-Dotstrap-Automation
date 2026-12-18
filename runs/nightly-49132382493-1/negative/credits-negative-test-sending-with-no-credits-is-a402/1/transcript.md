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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-1f95bb8b-2f5a-470c-88d2-be111e8bae7f` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-b4d9dbf3-5a98-418e-8e1b-ffc5464bba45` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-91107ffd-6dad-4f36-b8a5-2f09592e61e8` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-fafca8af-78b1-41b7-b585-381f219e15f5` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-483b694f-b873-414a-8f93-d697ab9f8063` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-6517f40f-b304-4d1b-97a3-eb6e01eca208` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-18ea195b-d91e-4ae3-9532-54633256e41a` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-1832e25c-593f-44a4-b118-d80598abbbc0` |
| 9 | `GET /v1/credits/balance` | 200 | 14 | `qa-f31cf0ac-5671-430b-a2f9-d660e3cb4ad6` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 5 | `qa-32a6fc95-0eef-4b3d-a819-a304924742a3` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-adcc77eb-a28e-4b65-a90d-d10396852930` |
| 12 | `POST /v1/auth/token` | 200 | 13 | `qa-862a6d6a-db5d-45e1-a0fa-920493b9911a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-bccac42a-a315-46bd-8029-d960e04cc095` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-ac0c693d-3e5f-41ca-ba48-85977da259c3` |
| 15 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-87356583-188c-4f95-9476-22435edf6d6a` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-15a60ec1-ea0f-4578-a06a-0cfb72fc6aa6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1f95bb8b-2f5a-470c-88d2-be111e8bae7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f95bb8b-2f5a-470c-88d2-be111e8bae7f
Content-Type: application/json

--- request body ---
{"handle":"qa-b09c933a290f","displayName":"QA b09c933a290f","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f95bb8b-2f5a-470c-88d2-be111e8bae7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-b09c933a290f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c109549-1ee1-4aeb-a5fc-f9de9ed036c0","handle":"qa-b09c933a290f","displayName":"QA b09c933a290f","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.136078668Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b4d9dbf3-5a98-418e-8e1b-ffc5464bba45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d9dbf3-5a98-418e-8e1b-ffc5464bba45
Content-Type: application/json

--- request body ---
{"handle":"qa-dbe81bf00260","displayName":"QA dbe81bf00260","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4d9dbf3-5a98-418e-8e1b-ffc5464bba45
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
Location: /v1/accounts/qa-dbe81bf00260
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0bdbdca6-913c-47e5-98f4-2a9be0877f8d","handle":"qa-dbe81bf00260","displayName":"QA dbe81bf00260","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.187342570Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-91107ffd-6dad-4f36-b8a5-2f09592e61e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91107ffd-6dad-4f36-b8a5-2f09592e61e8
Content-Type: application/json

--- request body ---
{"handle":"qa-b09c933a290f","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-91107ffd-6dad-4f36-b8a5-2f09592e61e8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c109549-1ee1-4aeb-a5fc-f9de9ed036c0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fafca8af-78b1-41b7-b585-381f219e15f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fafca8af-78b1-41b7-b585-381f219e15f5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dbe81bf00260","subject":"Many messages","message":"1"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-fafca8af-78b1-41b7-b585-381f219e15f5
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
Location: /v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","subject":"Many messages","status":"open","region":"eu","participants":["qa-b09c933a290f","qa-dbe81bf00260"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.246487064Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages
correlation: qa-483b694f-b873-414a-8f93-d697ab9f8063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-483b694f-b873-414a-8f93-d697ab9f8063
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-483b694f-b873-414a-8f93-d697ab9f8063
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

{"id":"msg_b2a151d7-03bd-41d2-8339-0cf1b4318f93","conversationId":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","sender":"qa-b09c933a290f","body":"2","createdAt":"2026-12-13T16:11:34.272192918Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages
correlation: qa-6517f40f-b304-4d1b-97a3-eb6e01eca208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6517f40f-b304-4d1b-97a3-eb6e01eca208
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-6517f40f-b304-4d1b-97a3-eb6e01eca208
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

{"id":"msg_219a5119-fd6c-49c0-bd9f-c5e579c61cd8","conversationId":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","sender":"qa-b09c933a290f","body":"3","createdAt":"2026-12-13T16:11:34.304749249Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages
correlation: qa-18ea195b-d91e-4ae3-9532-54633256e41a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18ea195b-d91e-4ae3-9532-54633256e41a
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-18ea195b-d91e-4ae3-9532-54633256e41a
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

{"id":"msg_5ca31e9c-993d-4c7c-a79b-63102d140747","conversationId":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","sender":"qa-b09c933a290f","body":"4","createdAt":"2026-12-13T16:11:34.327859748Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages
correlation: qa-1832e25c-593f-44a4-b118-d80598abbbc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1832e25c-593f-44a4-b118-d80598abbbc0
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-1832e25c-593f-44a4-b118-d80598abbbc0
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

{"id":"msg_b69a8f80-7298-46e7-ba8b-554453fc91cc","conversationId":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","sender":"qa-b09c933a290f","body":"5","createdAt":"2026-12-13T16:11:34.349045672Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-f31cf0ac-5671-430b-a2f9-d660e3cb4ad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31cf0ac-5671-430b-a2f9-d660e3cb4ad6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31cf0ac-5671-430b-a2f9-d660e3cb4ad6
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

{"balance":0,"currency":"credits","accountId":"acc_3c109549-1ee1-4aeb-a5fc-f9de9ed036c0"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages
correlation: qa-32a6fc95-0eef-4b3d-a819-a304924742a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32a6fc95-0eef-4b3d-a819-a304924742a3
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32a6fc95-0eef-4b3d-a819-a304924742a3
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed/messages","correlationId":"qa-32a6fc95-0eef-4b3d-a819-a304924742a3"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-adcc77eb-a28e-4b65-a90d-d10396852930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adcc77eb-a28e-4b65-a90d-d10396852930
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-adcc77eb-a28e-4b65-a90d-d10396852930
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

{"items":[{"id":"led_0fa3249c-5d24-40c0-a94f-5cec68ba490e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:34.136090202Z"},{"id":"led_6be2a34c-97de-4bb5-84b1-57bf5350305d","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_1090a45d-cdac-4067-988a-fd3d7e3429ed","createdAt":"2026-12-13T16:11:34.246436540Z"},{"id":"led_a7768a35-9b99-409a-8158-a2faa4c9cbf2","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_b2a151d7-03bd-41d2-8339-0cf1b4318f93","createdAt":"2026-12-13T16:11:34.272170977Z"},{"id":"led_a87cefd7-f337-43a6-b86d-1a44f68b2cff","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_219a5119-fd6c-49c0-bd9f-c5e579c61cd8","createdAt":"2026-12-13T16:11:34.304729814Z"},{"id":"led_98166e6d-6b51-43c5-861b-0058cbd9e2e0","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_5ca31e9c-993d-4c7c-a79b-63102d140747","createdAt":"2026-12-13T16:11:34.327839836Z"},{"id":"led_af9530d4-6c09-457b-bb28-dd7f2cf84b90","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_b69a8f80-7298-46e7-ba8b-554453fc91cc","createdAt":"2026-12-13T16:11:34.349018312Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-862a6d6a-db5d-45e1-a0fa-920493b9911a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-862a6d6a-db5d-45e1-a0fa-920493b9911a
Content-Type: application/json

--- request body ---
{"handle":"qa-dbe81bf00260","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-862a6d6a-db5d-45e1-a0fa-920493b9911a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0bdbdca6-913c-47e5-98f4-2a9be0877f8d"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bccac42a-a315-46bd-8029-d960e04cc095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bccac42a-a315-46bd-8029-d960e04cc095
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bccac42a-a315-46bd-8029-d960e04cc095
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
correlation: qa-ac0c693d-3e5f-41ca-ba48-85977da259c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac0c693d-3e5f-41ca-ba48-85977da259c3
Content-Type: application/json

--- request body ---
{"handle":"qa-dbe81bf00260","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac0c693d-3e5f-41ca-ba48-85977da259c3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac0c693d-3e5f-41ca-ba48-85977da259c3"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87356583-188c-4f95-9476-22435edf6d6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87356583-188c-4f95-9476-22435edf6d6a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87356583-188c-4f95-9476-22435edf6d6a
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
correlation: qa-15a60ec1-ea0f-4578-a06a-0cfb72fc6aa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15a60ec1-ea0f-4578-a06a-0cfb72fc6aa6
Content-Type: application/json

--- request body ---
{"handle":"qa-b09c933a290f","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15a60ec1-ea0f-4578-a06a-0cfb72fc6aa6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15a60ec1-ea0f-4578-a06a-0cfb72fc6aa6"}
```
