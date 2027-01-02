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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-c9438942-1f91-48a3-b93b-a8cbac7cb18d` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-1d785531-f776-40d5-bde4-86af1b454992` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-28975929-db13-4c7a-ba81-cd699b358764` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-c3e1c16b-1812-4582-8743-6caa27cc85fe` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-e8c50dd9-d3fb-470b-a2ef-b30a42d2b510` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-acd01393-943b-4620-ade7-fcdb14db8bc2` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-2bd307ef-f12d-4e18-aae8-31f19982c3d7` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-c9ea94e1-f1a0-45bd-8a13-54b9457b91c0` |
| 9 | `GET /v1/credits/balance` | 200 | 13 | `qa-8541d3a8-4b6b-46a5-b79d-3d02c04dbb84` |
| 10 | `POST /v1/conversations` | 402 | 16 | `qa-9e4435d9-bf8e-49ed-97ff-9134cc5897c4` |
| 11 | `GET /v1/credits/ledger` | 200 | 24 | `qa-73dcd65b-baad-4870-b87a-5cbbc7ac32a4` |
| 12 | `POST /v1/auth/token` | 200 | 19 | `qa-6822a418-a9fd-4334-94aa-422a4cc977b9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-3c52bf59-85eb-4bc7-a0d2-99a84909637c` |
| 14 | `POST /v1/auth/token` | 401 | 4 | `qa-8924f460-1967-4571-b26f-937168195059` |
| 15 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-fb4a229a-fc12-4081-bdfb-753127a730bc` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-719be439-d69d-4375-b120-806f1b9648b0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9438942-1f91-48a3-b93b-a8cbac7cb18d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9438942-1f91-48a3-b93b-a8cbac7cb18d
Content-Type: application/json

--- request body ---
{"handle":"qa-4c4432cbd98e","displayName":"QA 4c4432cbd98e","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9438942-1f91-48a3-b93b-a8cbac7cb18d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Location: /v1/accounts/qa-4c4432cbd98e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffc750b0-1fd2-4947-b324-39e11f7441f3","handle":"qa-4c4432cbd98e","displayName":"QA 4c4432cbd98e","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.091743277Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1d785531-f776-40d5-bde4-86af1b454992

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d785531-f776-40d5-bde4-86af1b454992
Content-Type: application/json

--- request body ---
{"handle":"qa-b0816963e03c","displayName":"QA b0816963e03c","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d785531-f776-40d5-bde4-86af1b454992
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-b0816963e03c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ca1e699-ad4a-4e45-a512-2c97286e1650","handle":"qa-b0816963e03c","displayName":"QA b0816963e03c","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.109080599Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-28975929-db13-4c7a-ba81-cd699b358764

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28975929-db13-4c7a-ba81-cd699b358764
Content-Type: application/json

--- request body ---
{"handle":"qa-4c4432cbd98e","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-28975929-db13-4c7a-ba81-cd699b358764
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffc750b0-1fd2-4947-b324-39e11f7441f3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c3e1c16b-1812-4582-8743-6caa27cc85fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3e1c16b-1812-4582-8743-6caa27cc85fe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0816963e03c","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3e1c16b-1812-4582-8743-6caa27cc85fe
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
Location: /v1/conversations/cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","subject":"Error contract","status":"open","region":"eu","participants":["qa-4c4432cbd98e","qa-b0816963e03c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.161304269Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9/messages
correlation: qa-e8c50dd9-d3fb-470b-a2ef-b30a42d2b510

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8c50dd9-d3fb-470b-a2ef-b30a42d2b510
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8c50dd9-d3fb-470b-a2ef-b30a42d2b510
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

{"id":"msg_c4e2a687-84d0-466b-b026-9633a38f5991","conversationId":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","sender":"qa-4c4432cbd98e","body":"2","createdAt":"2026-12-27T08:59:00.190792201Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9/messages
correlation: qa-acd01393-943b-4620-ade7-fcdb14db8bc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acd01393-943b-4620-ade7-fcdb14db8bc2
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-acd01393-943b-4620-ade7-fcdb14db8bc2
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

{"id":"msg_4999e42d-ed51-44ec-bd9e-a0da9c3f165d","conversationId":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","sender":"qa-4c4432cbd98e","body":"3","createdAt":"2026-12-27T08:59:00.211470928Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9/messages
correlation: qa-2bd307ef-f12d-4e18-aae8-31f19982c3d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bd307ef-f12d-4e18-aae8-31f19982c3d7
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bd307ef-f12d-4e18-aae8-31f19982c3d7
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

{"id":"msg_86fcc356-74f8-402f-a04a-23e1948705f5","conversationId":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","sender":"qa-4c4432cbd98e","body":"4","createdAt":"2026-12-27T08:59:00.230216767Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9/messages
correlation: qa-c9ea94e1-f1a0-45bd-8a13-54b9457b91c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ea94e1-f1a0-45bd-8a13-54b9457b91c0
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ea94e1-f1a0-45bd-8a13-54b9457b91c0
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

{"id":"msg_a0d07fa0-b5ca-4156-a76a-77172c01e0f2","conversationId":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","sender":"qa-4c4432cbd98e","body":"5","createdAt":"2026-12-27T08:59:00.242747032Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-8541d3a8-4b6b-46a5-b79d-3d02c04dbb84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8541d3a8-4b6b-46a5-b79d-3d02c04dbb84
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8541d3a8-4b6b-46a5-b79d-3d02c04dbb84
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

{"balance":0,"currency":"credits","accountId":"acc_ffc750b0-1fd2-4947-b324-39e11f7441f3"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-9e4435d9-bf8e-49ed-97ff-9134cc5897c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4435d9-bf8e-49ed-97ff-9134cc5897c4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0816963e03c","subject":"One more","message":"Hi"}

--- response: 402 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e4435d9-bf8e-49ed-97ff-9134cc5897c4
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-9e4435d9-bf8e-49ed-97ff-9134cc5897c4"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-73dcd65b-baad-4870-b87a-5cbbc7ac32a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73dcd65b-baad-4870-b87a-5cbbc7ac32a4
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-73dcd65b-baad-4870-b87a-5cbbc7ac32a4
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

{"items":[{"id":"led_61aa4418-22ef-4524-b918-218053522fb3","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:00.091760884Z"},{"id":"led_223a337d-3b4f-4414-bd63-662b136876c3","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ef65dfb8-6a8b-4fe5-bb76-ff2f3a5d7ba9","createdAt":"2026-12-27T08:59:00.161297458Z"},{"id":"led_ee59e900-7a45-43e4-b884-898f5ff3aff9","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_c4e2a687-84d0-466b-b026-9633a38f5991","createdAt":"2026-12-27T08:59:00.190781044Z"},{"id":"led_55bb9637-3270-42e0-a2e0-0457257474bd","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_4999e42d-ed51-44ec-bd9e-a0da9c3f165d","createdAt":"2026-12-27T08:59:00.211458660Z"},{"id":"led_ffd19035-bdd7-45f2-aee9-0132c61a79a3","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_86fcc356-74f8-402f-a04a-23e1948705f5","createdAt":"2026-12-27T08:59:00.230207944Z"},{"id":"led_51306146-f217-4df2-a8c1-6aa873a51b80","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_a0d07fa0-b5ca-4156-a76a-77172c01e0f2","createdAt":"2026-12-27T08:59:00.242740933Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-6822a418-a9fd-4334-94aa-422a4cc977b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6822a418-a9fd-4334-94aa-422a4cc977b9
Content-Type: application/json

--- request body ---
{"handle":"qa-b0816963e03c","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6822a418-a9fd-4334-94aa-422a4cc977b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ca1e699-ad4a-4e45-a512-2c97286e1650"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c52bf59-85eb-4bc7-a0d2-99a84909637c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c52bf59-85eb-4bc7-a0d2-99a84909637c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c52bf59-85eb-4bc7-a0d2-99a84909637c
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
correlation: qa-8924f460-1967-4571-b26f-937168195059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8924f460-1967-4571-b26f-937168195059
Content-Type: application/json

--- request body ---
{"handle":"qa-b0816963e03c","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8924f460-1967-4571-b26f-937168195059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8924f460-1967-4571-b26f-937168195059"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb4a229a-fc12-4081-bdfb-753127a730bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb4a229a-fc12-4081-bdfb-753127a730bc
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb4a229a-fc12-4081-bdfb-753127a730bc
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
correlation: qa-719be439-d69d-4375-b120-806f1b9648b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719be439-d69d-4375-b120-806f1b9648b0
Content-Type: application/json

--- request body ---
{"handle":"qa-4c4432cbd98e","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-719be439-d69d-4375-b120-806f1b9648b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-719be439-d69d-4375-b120-806f1b9648b0"}
```
