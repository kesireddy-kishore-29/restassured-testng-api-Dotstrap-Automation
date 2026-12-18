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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-1133b2a4-cdae-4005-8ea7-321bee84ef96` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-b1e5c652-f31d-41fa-827e-533512629e80` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-0f389035-f820-41df-bd00-e4de28057c48` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-bdbceba5-6a5a-4a2a-8090-4451cd7520fd` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-b5d57fcd-3ad0-44d1-8a03-b1e373476304` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-afc67aa7-321d-455b-bd9a-6442e6365f57` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-7eba6207-7c70-4b64-86e6-5b0491a87f5c` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 60 | `qa-455e94c4-0a92-4ef9-a923-9908275aa603` |
| 9 | `GET /v1/credits/balance` | 200 | 18 | `qa-bda94abb-beb0-40b0-ae37-e887d61bd84b` |
| 10 | `POST /v1/conversations` | 402 | 28 | `qa-8981a0d4-6d1b-47d1-93aa-4d759e357980` |
| 11 | `GET /v1/credits/ledger` | 200 | 32 | `qa-6688bb91-5a3c-41b2-b4fe-3bbd3047b927` |
| 12 | `POST /v1/auth/token` | 200 | 19 | `qa-0da087b0-fb52-43e5-9552-7a983ec5295b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-84fa6b93-547c-4dc4-98af-95b29f2f5dba` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-cdfb8b3c-d4f6-4896-a164-65a4368f34f9` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-feaed5cc-0551-41b9-85fa-c92440405524` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-aeeb26a1-0df1-47e2-8209-8fa573d9e5f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1133b2a4-cdae-4005-8ea7-321bee84ef96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1133b2a4-cdae-4005-8ea7-321bee84ef96
Content-Type: application/json

--- request body ---
{"handle":"qa-7cd10fa6cb83","displayName":"QA 7cd10fa6cb83","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1133b2a4-cdae-4005-8ea7-321bee84ef96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Location: /v1/accounts/qa-7cd10fa6cb83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62a1583c-8192-4710-91d4-277c1212e6d0","handle":"qa-7cd10fa6cb83","displayName":"QA 7cd10fa6cb83","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.439450599Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b1e5c652-f31d-41fa-827e-533512629e80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1e5c652-f31d-41fa-827e-533512629e80
Content-Type: application/json

--- request body ---
{"handle":"qa-461b518eee23","displayName":"QA 461b518eee23","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1e5c652-f31d-41fa-827e-533512629e80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Location: /v1/accounts/qa-461b518eee23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b53fa5d5-51f2-4604-b19c-732686c01710","handle":"qa-461b518eee23","displayName":"QA 461b518eee23","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.487509654Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0f389035-f820-41df-bd00-e4de28057c48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f389035-f820-41df-bd00-e4de28057c48
Content-Type: application/json

--- request body ---
{"handle":"qa-7cd10fa6cb83","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f389035-f820-41df-bd00-e4de28057c48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62a1583c-8192-4710-91d4-277c1212e6d0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bdbceba5-6a5a-4a2a-8090-4451cd7520fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdbceba5-6a5a-4a2a-8090-4451cd7520fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-461b518eee23","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdbceba5-6a5a-4a2a-8090-4451cd7520fd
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
Location: /v1/conversations/cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","subject":"Error contract","status":"open","region":"eu","participants":["qa-7cd10fa6cb83","qa-461b518eee23"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.573362838Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02/messages
correlation: qa-b5d57fcd-3ad0-44d1-8a03-b1e373476304

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d57fcd-3ad0-44d1-8a03-b1e373476304
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5d57fcd-3ad0-44d1-8a03-b1e373476304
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

{"id":"msg_75993b3b-96d7-4a8e-a635-22021961735a","conversationId":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","sender":"qa-7cd10fa6cb83","body":"2","createdAt":"2026-12-17T08:35:59.605765293Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02/messages
correlation: qa-afc67aa7-321d-455b-bd9a-6442e6365f57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afc67aa7-321d-455b-bd9a-6442e6365f57
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-afc67aa7-321d-455b-bd9a-6442e6365f57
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

{"id":"msg_7d8fb098-0f5a-417a-aeb4-5edc54fd9b74","conversationId":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","sender":"qa-7cd10fa6cb83","body":"3","createdAt":"2026-12-17T08:35:59.666025542Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02/messages
correlation: qa-7eba6207-7c70-4b64-86e6-5b0491a87f5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eba6207-7c70-4b64-86e6-5b0491a87f5c
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7eba6207-7c70-4b64-86e6-5b0491a87f5c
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

{"id":"msg_23b9f771-b5ae-4a5f-b3eb-01a4f8413615","conversationId":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","sender":"qa-7cd10fa6cb83","body":"4","createdAt":"2026-12-17T08:35:59.704159150Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02/messages
correlation: qa-455e94c4-0a92-4ef9-a923-9908275aa603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-455e94c4-0a92-4ef9-a923-9908275aa603
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-455e94c4-0a92-4ef9-a923-9908275aa603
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

{"id":"msg_b6597fdb-bcfd-43c5-a308-3741398cfcf9","conversationId":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","sender":"qa-7cd10fa6cb83","body":"5","createdAt":"2026-12-17T08:35:59.772782531Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-bda94abb-beb0-40b0-ae37-e887d61bd84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bda94abb-beb0-40b0-ae37-e887d61bd84b
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bda94abb-beb0-40b0-ae37-e887d61bd84b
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

{"balance":0,"currency":"credits","accountId":"acc_62a1583c-8192-4710-91d4-277c1212e6d0"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-8981a0d4-6d1b-47d1-93aa-4d759e357980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8981a0d4-6d1b-47d1-93aa-4d759e357980
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-461b518eee23","subject":"One more","message":"Hi"}

--- response: 402 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8981a0d4-6d1b-47d1-93aa-4d759e357980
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-8981a0d4-6d1b-47d1-93aa-4d759e357980"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6688bb91-5a3c-41b2-b4fe-3bbd3047b927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6688bb91-5a3c-41b2-b4fe-3bbd3047b927
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6688bb91-5a3c-41b2-b4fe-3bbd3047b927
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

{"items":[{"id":"led_ecce5f52-dd8e-4ccd-8440-ea80528b56da","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:35:59.439474824Z"},{"id":"led_b7a48eac-42e7-4af3-bbe4-9ab5b83e5caa","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_9dcda726-722c-4edd-b26f-68f3e5fdad02","createdAt":"2026-12-17T08:35:59.573346707Z"},{"id":"led_60c85c93-e0c8-47b5-8b57-1f035be1b2e9","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_75993b3b-96d7-4a8e-a635-22021961735a","createdAt":"2026-12-17T08:35:59.605745216Z"},{"id":"led_8a579095-47e5-4dd5-b9b7-8fe715734a91","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_7d8fb098-0f5a-417a-aeb4-5edc54fd9b74","createdAt":"2026-12-17T08:35:59.665990988Z"},{"id":"led_53231d00-b630-468b-8e75-d98f4aa0a553","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_23b9f771-b5ae-4a5f-b3eb-01a4f8413615","createdAt":"2026-12-17T08:35:59.704151286Z"},{"id":"led_7354a750-c1e2-41ad-a87f-272bccbf297c","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_b6597fdb-bcfd-43c5-a308-3741398cfcf9","createdAt":"2026-12-17T08:35:59.772765981Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-0da087b0-fb52-43e5-9552-7a983ec5295b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da087b0-fb52-43e5-9552-7a983ec5295b
Content-Type: application/json

--- request body ---
{"handle":"qa-461b518eee23","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0da087b0-fb52-43e5-9552-7a983ec5295b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b53fa5d5-51f2-4604-b19c-732686c01710"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84fa6b93-547c-4dc4-98af-95b29f2f5dba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84fa6b93-547c-4dc4-98af-95b29f2f5dba
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84fa6b93-547c-4dc4-98af-95b29f2f5dba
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
correlation: qa-cdfb8b3c-d4f6-4896-a164-65a4368f34f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdfb8b3c-d4f6-4896-a164-65a4368f34f9
Content-Type: application/json

--- request body ---
{"handle":"qa-461b518eee23","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdfb8b3c-d4f6-4896-a164-65a4368f34f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cdfb8b3c-d4f6-4896-a164-65a4368f34f9"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-feaed5cc-0551-41b9-85fa-c92440405524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feaed5cc-0551-41b9-85fa-c92440405524
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-feaed5cc-0551-41b9-85fa-c92440405524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 9
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-aeeb26a1-0df1-47e2-8209-8fa573d9e5f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeeb26a1-0df1-47e2-8209-8fa573d9e5f9
Content-Type: application/json

--- request body ---
{"handle":"qa-7cd10fa6cb83","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aeeb26a1-0df1-47e2-8209-8fa573d9e5f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aeeb26a1-0df1-47e2-8209-8fa573d9e5f9"}
```
