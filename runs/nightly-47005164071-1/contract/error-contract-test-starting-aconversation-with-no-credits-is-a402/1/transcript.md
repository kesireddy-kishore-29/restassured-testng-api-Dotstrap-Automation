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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-40ea17c8-9467-434f-b274-8243f21fa7ae` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-cb5f2a99-f47d-4cde-a91e-0fe15b6d5131` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-da40e9c6-b4d4-4ff8-bf41-ca190040e2a9` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-78837bd0-a8ea-4279-862a-44631d2cab6f` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-1e4ef176-8b36-49f7-ab00-08b1a351702e` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-7b6ed080-cf31-4707-979a-24b9b6f062ae` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-672d335c-0eea-4694-b99c-f7c38cb68ee9` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-fd685e4e-feba-48c2-8d78-ea357483309c` |
| 9 | `GET /v1/credits/balance` | 200 | 22 | `qa-1f87bbe5-c35a-4260-ba5c-2e21b68f5c51` |
| 10 | `POST /v1/conversations` | 402 | 5 | `qa-1a70951a-9378-4a11-a757-7e78c37107fb` |
| 11 | `GET /v1/credits/ledger` | 200 | 9 | `qa-4c47ff49-8297-426d-9ed3-cb7e9b45c783` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-8d0973b0-c340-4e06-8d3e-13b51defe3f1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b9d58798-4208-4d6c-8ead-c5ec26837d74` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-63119245-b400-444d-8f1f-e946f291701e` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-8e9694f0-3e3f-4dba-8290-6dc65b7b2295` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-a0136606-597d-45ff-9b4a-9b6c3ea55158` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-40ea17c8-9467-434f-b274-8243f21fa7ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40ea17c8-9467-434f-b274-8243f21fa7ae
Content-Type: application/json

--- request body ---
{"handle":"qa-6a953a1e4935","displayName":"QA 6a953a1e4935","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-40ea17c8-9467-434f-b274-8243f21fa7ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-6a953a1e4935
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc85141c-5cbd-445a-896e-8f65dc124d2a","handle":"qa-6a953a1e4935","displayName":"QA 6a953a1e4935","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.590248875Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb5f2a99-f47d-4cde-a91e-0fe15b6d5131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb5f2a99-f47d-4cde-a91e-0fe15b6d5131
Content-Type: application/json

--- request body ---
{"handle":"qa-0245b93e5203","displayName":"QA 0245b93e5203","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb5f2a99-f47d-4cde-a91e-0fe15b6d5131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Location: /v1/accounts/qa-0245b93e5203
X-Served-Region: eu
Content-Length: 181

{"id":"acc_718de8c2-f7d2-4451-a7e3-0f67ef48953b","handle":"qa-0245b93e5203","displayName":"QA 0245b93e5203","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.627166957Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-da40e9c6-b4d4-4ff8-bf41-ca190040e2a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da40e9c6-b4d4-4ff8-bf41-ca190040e2a9
Content-Type: application/json

--- request body ---
{"handle":"qa-6a953a1e4935","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-da40e9c6-b4d4-4ff8-bf41-ca190040e2a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc85141c-5cbd-445a-896e-8f65dc124d2a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-78837bd0-a8ea-4279-862a-44631d2cab6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78837bd0-a8ea-4279-862a-44631d2cab6f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0245b93e5203","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-78837bd0-a8ea-4279-862a-44631d2cab6f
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
Location: /v1/conversations/cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","subject":"Error contract","status":"open","region":"eu","participants":["qa-6a953a1e4935","qa-0245b93e5203"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.665316733Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87/messages
correlation: qa-1e4ef176-8b36-49f7-ab00-08b1a351702e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e4ef176-8b36-49f7-ab00-08b1a351702e
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e4ef176-8b36-49f7-ab00-08b1a351702e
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

{"id":"msg_dff998ed-f821-47fd-9a52-0b4ec80e39d6","conversationId":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","sender":"qa-6a953a1e4935","body":"2","createdAt":"2026-12-03T00:40:41.696587777Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87/messages
correlation: qa-7b6ed080-cf31-4707-979a-24b9b6f062ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b6ed080-cf31-4707-979a-24b9b6f062ae
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b6ed080-cf31-4707-979a-24b9b6f062ae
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

{"id":"msg_096758c0-0fe4-4a2a-a13b-a4c00d6e000b","conversationId":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","sender":"qa-6a953a1e4935","body":"3","createdAt":"2026-12-03T00:40:41.723239346Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87/messages
correlation: qa-672d335c-0eea-4694-b99c-f7c38cb68ee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-672d335c-0eea-4694-b99c-f7c38cb68ee9
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-672d335c-0eea-4694-b99c-f7c38cb68ee9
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

{"id":"msg_4eb42cb5-02c8-4e4a-90b5-990b1235892d","conversationId":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","sender":"qa-6a953a1e4935","body":"4","createdAt":"2026-12-03T00:40:41.760388346Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87/messages
correlation: qa-fd685e4e-feba-48c2-8d78-ea357483309c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd685e4e-feba-48c2-8d78-ea357483309c
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd685e4e-feba-48c2-8d78-ea357483309c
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

{"id":"msg_1120e0ea-552a-4147-9b5e-bdc45e5b9a72","conversationId":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","sender":"qa-6a953a1e4935","body":"5","createdAt":"2026-12-03T00:40:41.788435055Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-1f87bbe5-c35a-4260-ba5c-2e21b68f5c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f87bbe5-c35a-4260-ba5c-2e21b68f5c51
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f87bbe5-c35a-4260-ba5c-2e21b68f5c51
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

{"balance":0,"currency":"credits","accountId":"acc_cc85141c-5cbd-445a-896e-8f65dc124d2a"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-1a70951a-9378-4a11-a757-7e78c37107fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a70951a-9378-4a11-a757-7e78c37107fb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0245b93e5203","subject":"One more","message":"Hi"}

--- response: 402 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a70951a-9378-4a11-a757-7e78c37107fb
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-1a70951a-9378-4a11-a757-7e78c37107fb"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4c47ff49-8297-426d-9ed3-cb7e9b45c783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c47ff49-8297-426d-9ed3-cb7e9b45c783
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c47ff49-8297-426d-9ed3-cb7e9b45c783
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

{"items":[{"id":"led_f76d2e79-47f9-423b-8003-ad93007b5da4","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:41.590253943Z"},{"id":"led_54fbdc4e-a280-458e-a04b-fec916635aed","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_3fc84e39-51f3-48b8-9d83-f81f3236bc87","createdAt":"2026-12-03T00:40:41.665312597Z"},{"id":"led_e452f296-5e2f-473d-ac79-3c3b6d506b11","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_dff998ed-f821-47fd-9a52-0b4ec80e39d6","createdAt":"2026-12-03T00:40:41.696582669Z"},{"id":"led_6b1348b1-0cdc-4f78-bfea-6c4fda30687f","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_096758c0-0fe4-4a2a-a13b-a4c00d6e000b","createdAt":"2026-12-03T00:40:41.723226166Z"},{"id":"led_9ece841c-51a5-4661-b1f7-56347832ed49","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_4eb42cb5-02c8-4e4a-90b5-990b1235892d","createdAt":"2026-12-03T00:40:41.760381105Z"},{"id":"led_5c204709-5f25-4e94-8d89-de4d7af92c8c","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_1120e0ea-552a-4147-9b5e-bdc45e5b9a72","createdAt":"2026-12-03T00:40:41.788428455Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-8d0973b0-c340-4e06-8d3e-13b51defe3f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0973b0-c340-4e06-8d3e-13b51defe3f1
Content-Type: application/json

--- request body ---
{"handle":"qa-0245b93e5203","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0973b0-c340-4e06-8d3e-13b51defe3f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_718de8c2-f7d2-4451-a7e3-0f67ef48953b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9d58798-4208-4d6c-8ead-c5ec26837d74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9d58798-4208-4d6c-8ead-c5ec26837d74
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9d58798-4208-4d6c-8ead-c5ec26837d74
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
correlation: qa-63119245-b400-444d-8f1f-e946f291701e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63119245-b400-444d-8f1f-e946f291701e
Content-Type: application/json

--- request body ---
{"handle":"qa-0245b93e5203","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63119245-b400-444d-8f1f-e946f291701e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63119245-b400-444d-8f1f-e946f291701e"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e9694f0-3e3f-4dba-8290-6dc65b7b2295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9694f0-3e3f-4dba-8290-6dc65b7b2295
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e9694f0-3e3f-4dba-8290-6dc65b7b2295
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
correlation: qa-a0136606-597d-45ff-9b4a-9b6c3ea55158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0136606-597d-45ff-9b4a-9b6c3ea55158
Content-Type: application/json

--- request body ---
{"handle":"qa-6a953a1e4935","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0136606-597d-45ff-9b4a-9b6c3ea55158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0136606-597d-45ff-9b4a-9b6c3ea55158"}
```
