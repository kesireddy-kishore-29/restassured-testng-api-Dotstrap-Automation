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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-0f40baa5-a8e3-4e9e-90b4-4625cb56f260` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-f94a02de-a538-4fea-be0b-02623c57962a` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-128c0bbf-84b4-46fc-b273-d39500d12581` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-3d2a3644-1286-4041-9dd7-23831f969e3e` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-a7355bcf-b025-43fa-993c-7bd8412f89e1` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-5d1faa64-809b-4245-ac1f-eaa4e33eab28` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-02ac04b6-ed47-4b4a-a96f-c11aabf487c7` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 32 | `qa-2ee5250c-e699-412d-914f-202b16791faa` |
| 9 | `GET /v1/credits/balance` | 200 | 13 | `qa-44707d4f-94ed-45e6-92e5-499d9d701a6b` |
| 10 | `POST /v1/conversations` | 402 | 15 | `qa-e84190ca-da4f-45d4-81ea-87a8fb1e6200` |
| 11 | `GET /v1/credits/ledger` | 200 | 33 | `qa-45e3edc3-8dd3-427f-b0a5-c9c2e129d9a4` |
| 12 | `POST /v1/auth/token` | 200 | 18 | `qa-bad4ae78-c204-466b-9c5e-f6ef1a2638f6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8e58d0c3-9476-410c-8e66-ec331bef822d` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-19ab57df-88ff-453d-b402-ccf6399a468f` |
| 15 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-1a79b91f-7c6d-4251-8232-4ebfb69961f9` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-49f92309-41c2-4b8e-9fdd-e56377d590ac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0f40baa5-a8e3-4e9e-90b4-4625cb56f260

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f40baa5-a8e3-4e9e-90b4-4625cb56f260
Content-Type: application/json

--- request body ---
{"handle":"qa-b4afe62f75e2","displayName":"QA b4afe62f75e2","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f40baa5-a8e3-4e9e-90b4-4625cb56f260
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Location: /v1/accounts/qa-b4afe62f75e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_524b0653-6cf6-44d1-a247-6748ad82c502","handle":"qa-b4afe62f75e2","displayName":"QA b4afe62f75e2","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.237442196Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f94a02de-a538-4fea-be0b-02623c57962a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f94a02de-a538-4fea-be0b-02623c57962a
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1952cb8238","displayName":"QA 1c1952cb8238","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f94a02de-a538-4fea-be0b-02623c57962a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Location: /v1/accounts/qa-1c1952cb8238
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac850bac-ed07-466a-89b9-f10f3eb694ce","handle":"qa-1c1952cb8238","displayName":"QA 1c1952cb8238","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.266859180Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-128c0bbf-84b4-46fc-b273-d39500d12581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-128c0bbf-84b4-46fc-b273-d39500d12581
Content-Type: application/json

--- request body ---
{"handle":"qa-b4afe62f75e2","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-128c0bbf-84b4-46fc-b273-d39500d12581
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_524b0653-6cf6-44d1-a247-6748ad82c502"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3d2a3644-1286-4041-9dd7-23831f969e3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d2a3644-1286-4041-9dd7-23831f969e3e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c1952cb8238","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d2a3644-1286-4041-9dd7-23831f969e3e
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
Location: /v1/conversations/cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","subject":"Error contract","status":"open","region":"eu","participants":["qa-b4afe62f75e2","qa-1c1952cb8238"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.316588434Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f/messages
correlation: qa-a7355bcf-b025-43fa-993c-7bd8412f89e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7355bcf-b025-43fa-993c-7bd8412f89e1
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7355bcf-b025-43fa-993c-7bd8412f89e1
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

{"id":"msg_b4b5ca85-5cc6-40c8-8e65-87f4acef4979","conversationId":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","sender":"qa-b4afe62f75e2","body":"2","createdAt":"2026-12-18T08:28:19.341408874Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f/messages
correlation: qa-5d1faa64-809b-4245-ac1f-eaa4e33eab28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d1faa64-809b-4245-ac1f-eaa4e33eab28
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d1faa64-809b-4245-ac1f-eaa4e33eab28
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

{"id":"msg_11fc6b65-151c-459c-8431-1b5f39fce9d0","conversationId":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","sender":"qa-b4afe62f75e2","body":"3","createdAt":"2026-12-18T08:28:19.381207572Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f/messages
correlation: qa-02ac04b6-ed47-4b4a-a96f-c11aabf487c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02ac04b6-ed47-4b4a-a96f-c11aabf487c7
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-02ac04b6-ed47-4b4a-a96f-c11aabf487c7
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

{"id":"msg_2493f672-a31d-4697-ac4e-61e4fc33f8eb","conversationId":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","sender":"qa-b4afe62f75e2","body":"4","createdAt":"2026-12-18T08:28:19.411597714Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f/messages
correlation: qa-2ee5250c-e699-412d-914f-202b16791faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ee5250c-e699-412d-914f-202b16791faa
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ee5250c-e699-412d-914f-202b16791faa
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

{"id":"msg_8c69a9df-901d-48d8-8fd7-769965d24b9e","conversationId":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","sender":"qa-b4afe62f75e2","body":"5","createdAt":"2026-12-18T08:28:19.462206296Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-44707d4f-94ed-45e6-92e5-499d9d701a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44707d4f-94ed-45e6-92e5-499d9d701a6b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-44707d4f-94ed-45e6-92e5-499d9d701a6b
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

{"balance":0,"currency":"credits","accountId":"acc_524b0653-6cf6-44d1-a247-6748ad82c502"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-e84190ca-da4f-45d4-81ea-87a8fb1e6200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84190ca-da4f-45d4-81ea-87a8fb1e6200
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c1952cb8238","subject":"One more","message":"Hi"}

--- response: 402 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e84190ca-da4f-45d4-81ea-87a8fb1e6200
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-e84190ca-da4f-45d4-81ea-87a8fb1e6200"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-45e3edc3-8dd3-427f-b0a5-c9c2e129d9a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45e3edc3-8dd3-427f-b0a5-c9c2e129d9a4
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-45e3edc3-8dd3-427f-b0a5-c9c2e129d9a4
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

{"items":[{"id":"led_8a75c38d-0809-42e6-8e63-c0fec9cf1094","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:19.237448050Z"},{"id":"led_eeff4867-e113-4550-a07a-905607e4c7c4","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_bdd4e120-9dc7-4226-83a4-fbccac2e148f","createdAt":"2026-12-18T08:28:19.316576047Z"},{"id":"led_1cb5e9e0-8797-4d95-b65d-e7fe1759b8ce","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_b4b5ca85-5cc6-40c8-8e65-87f4acef4979","createdAt":"2026-12-18T08:28:19.341400216Z"},{"id":"led_f41335d4-2872-4484-b58f-c143a4d455f8","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_11fc6b65-151c-459c-8431-1b5f39fce9d0","createdAt":"2026-12-18T08:28:19.381198690Z"},{"id":"led_a5834eca-781f-48c0-b38e-c4dde166fa18","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_2493f672-a31d-4697-ac4e-61e4fc33f8eb","createdAt":"2026-12-18T08:28:19.411589842Z"},{"id":"led_7aff11fe-21a6-439d-a128-4330afbf508f","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_8c69a9df-901d-48d8-8fd7-769965d24b9e","createdAt":"2026-12-18T08:28:19.462197332Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-bad4ae78-c204-466b-9c5e-f6ef1a2638f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad4ae78-c204-466b-9c5e-f6ef1a2638f6
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1952cb8238","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bad4ae78-c204-466b-9c5e-f6ef1a2638f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac850bac-ed07-466a-89b9-f10f3eb694ce"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e58d0c3-9476-410c-8e66-ec331bef822d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e58d0c3-9476-410c-8e66-ec331bef822d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e58d0c3-9476-410c-8e66-ec331bef822d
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
correlation: qa-19ab57df-88ff-453d-b402-ccf6399a468f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ab57df-88ff-453d-b402-ccf6399a468f
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1952cb8238","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19ab57df-88ff-453d-b402-ccf6399a468f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19ab57df-88ff-453d-b402-ccf6399a468f"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a79b91f-7c6d-4251-8232-4ebfb69961f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a79b91f-7c6d-4251-8232-4ebfb69961f9
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a79b91f-7c6d-4251-8232-4ebfb69961f9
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
correlation: qa-49f92309-41c2-4b8e-9fdd-e56377d590ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49f92309-41c2-4b8e-9fdd-e56377d590ac
Content-Type: application/json

--- request body ---
{"handle":"qa-b4afe62f75e2","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49f92309-41c2-4b8e-9fdd-e56377d590ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-49f92309-41c2-4b8e-9fdd-e56377d590ac"}
```
