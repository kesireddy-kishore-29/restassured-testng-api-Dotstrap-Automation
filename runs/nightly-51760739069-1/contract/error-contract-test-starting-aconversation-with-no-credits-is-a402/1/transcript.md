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
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-66593bee-6a60-4f36-aff6-00fc94b07c3e` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-20563ee0-d0c9-49e8-bdd4-caedaf322129` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-9e2563a6-894b-4279-bdcf-e62f4ffb72d1` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-7017594f-c37c-49e3-9381-82edf44c03ba` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-a7f349cc-80b7-4929-94b8-b2fde19b0f67` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 27 | `qa-f3876229-ecde-44f6-ba54-afe35fd32224` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 43 | `qa-9651690b-6d2f-404d-99b3-d5cdd355e721` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-c5aab82c-38f3-493d-aafb-d6fdd80dca01` |
| 9 | `GET /v1/credits/balance` | 200 | 27 | `qa-337a0730-88b5-49e2-aa30-d9ef00b0cc34` |
| 10 | `POST /v1/conversations` | 402 | 36 | `qa-d00a35b7-ce72-42a0-8f4a-e74d576389ae` |
| 11 | `GET /v1/credits/ledger` | 200 | 31 | `qa-849b2a47-9fe0-4df4-99e3-65885ab9ec8f` |
| 12 | `POST /v1/auth/token` | 200 | 19 | `qa-314e5395-7266-48b0-9720-0c0a42e2aacd` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-7674b84f-0dbb-4836-89c5-e47886466c6e` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-081fe46e-ba7d-4432-a95d-91cc0fced83b` |
| 15 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6861f9e4-162e-437c-bd4a-0728212726d4` |
| 16 | `POST /v1/auth/token` | 401 | 4 | `qa-60aa021b-c457-4e5a-84b9-18e5055c8e92` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66593bee-6a60-4f36-aff6-00fc94b07c3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66593bee-6a60-4f36-aff6-00fc94b07c3e
Content-Type: application/json

--- request body ---
{"handle":"qa-9903d04ca767","displayName":"QA 9903d04ca767","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-66593bee-6a60-4f36-aff6-00fc94b07c3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Location: /v1/accounts/qa-9903d04ca767
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a688588-aa49-4ca9-aaed-a6fee7e6b78b","handle":"qa-9903d04ca767","displayName":"QA 9903d04ca767","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.367523682Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-20563ee0-d0c9-49e8-bdd4-caedaf322129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20563ee0-d0c9-49e8-bdd4-caedaf322129
Content-Type: application/json

--- request body ---
{"handle":"qa-1d56dda93dd1","displayName":"QA 1d56dda93dd1","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-20563ee0-d0c9-49e8-bdd4-caedaf322129
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Location: /v1/accounts/qa-1d56dda93dd1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a59d258a-f0ed-4abf-9f8b-ec8d848ea36f","handle":"qa-1d56dda93dd1","displayName":"QA 1d56dda93dd1","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.442843620Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e2563a6-894b-4279-bdcf-e62f4ffb72d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2563a6-894b-4279-bdcf-e62f4ffb72d1
Content-Type: application/json

--- request body ---
{"handle":"qa-9903d04ca767","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e2563a6-894b-4279-bdcf-e62f4ffb72d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a688588-aa49-4ca9-aaed-a6fee7e6b78b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7017594f-c37c-49e3-9381-82edf44c03ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7017594f-c37c-49e3-9381-82edf44c03ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1d56dda93dd1","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7017594f-c37c-49e3-9381-82edf44c03ba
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
Location: /v1/conversations/cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","subject":"Error contract","status":"open","region":"eu","participants":["qa-9903d04ca767","qa-1d56dda93dd1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.592333383Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533/messages
correlation: qa-a7f349cc-80b7-4929-94b8-b2fde19b0f67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7f349cc-80b7-4929-94b8-b2fde19b0f67
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7f349cc-80b7-4929-94b8-b2fde19b0f67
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

{"id":"msg_61e05393-a245-459f-a0d9-d2414b87ff29","conversationId":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","sender":"qa-9903d04ca767","body":"2","createdAt":"2026-12-25T09:11:14.624513177Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533/messages
correlation: qa-f3876229-ecde-44f6-ba54-afe35fd32224

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3876229-ecde-44f6-ba54-afe35fd32224
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3876229-ecde-44f6-ba54-afe35fd32224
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

{"id":"msg_63ea9fea-24a8-462a-867a-c08ab133a3b5","conversationId":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","sender":"qa-9903d04ca767","body":"3","createdAt":"2026-12-25T09:11:14.792540189Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533/messages
correlation: qa-9651690b-6d2f-404d-99b3-d5cdd355e721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9651690b-6d2f-404d-99b3-d5cdd355e721
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9651690b-6d2f-404d-99b3-d5cdd355e721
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

{"id":"msg_a0f0107e-e808-4cdd-8583-6df6218a33ce","conversationId":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","sender":"qa-9903d04ca767","body":"4","createdAt":"2026-12-25T09:11:14.893411207Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533/messages
correlation: qa-c5aab82c-38f3-493d-aafb-d6fdd80dca01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5aab82c-38f3-493d-aafb-d6fdd80dca01
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5aab82c-38f3-493d-aafb-d6fdd80dca01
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

{"id":"msg_850be51e-e9f8-4e03-a643-4f4e60ca5705","conversationId":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","sender":"qa-9903d04ca767","body":"5","createdAt":"2026-12-25T09:11:14.948208613Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-337a0730-88b5-49e2-aa30-d9ef00b0cc34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-337a0730-88b5-49e2-aa30-d9ef00b0cc34
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-337a0730-88b5-49e2-aa30-d9ef00b0cc34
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

{"balance":0,"currency":"credits","accountId":"acc_2a688588-aa49-4ca9-aaed-a6fee7e6b78b"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-d00a35b7-ce72-42a0-8f4a-e74d576389ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d00a35b7-ce72-42a0-8f4a-e74d576389ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1d56dda93dd1","subject":"One more","message":"Hi"}

--- response: 402 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d00a35b7-ce72-42a0-8f4a-e74d576389ae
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-d00a35b7-ce72-42a0-8f4a-e74d576389ae"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-849b2a47-9fe0-4df4-99e3-65885ab9ec8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-849b2a47-9fe0-4df4-99e3-65885ab9ec8f
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-849b2a47-9fe0-4df4-99e3-65885ab9ec8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_785ee6c7-a272-447b-874d-c0111fb9e583","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:14.367540537Z"},{"id":"led_609270a9-a196-401f-bf87-863c172c1590","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_a1de4b1d-af3f-4ce6-a08f-236e07302533","createdAt":"2026-12-25T09:11:14.592322617Z"},{"id":"led_b2887ff0-d72d-49ad-998d-60467fdf91ee","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_61e05393-a245-459f-a0d9-d2414b87ff29","createdAt":"2026-12-25T09:11:14.624499347Z"},{"id":"led_efbb01f1-23de-4b97-b8b1-67c51da5149e","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_63ea9fea-24a8-462a-867a-c08ab133a3b5","createdAt":"2026-12-25T09:11:14.792532368Z"},{"id":"led_86167378-7e95-4e98-ad40-10925e3c38a6","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_a0f0107e-e808-4cdd-8583-6df6218a33ce","createdAt":"2026-12-25T09:11:14.893384166Z"},{"id":"led_2b612b41-0615-4a3e-9cbe-d362ae57b2cf","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_850be51e-e9f8-4e03-a643-4f4e60ca5705","createdAt":"2026-12-25T09:11:14.948197596Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-314e5395-7266-48b0-9720-0c0a42e2aacd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-314e5395-7266-48b0-9720-0c0a42e2aacd
Content-Type: application/json

--- request body ---
{"handle":"qa-1d56dda93dd1","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-314e5395-7266-48b0-9720-0c0a42e2aacd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a59d258a-f0ed-4abf-9f8b-ec8d848ea36f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7674b84f-0dbb-4836-89c5-e47886466c6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7674b84f-0dbb-4836-89c5-e47886466c6e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7674b84f-0dbb-4836-89c5-e47886466c6e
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
correlation: qa-081fe46e-ba7d-4432-a95d-91cc0fced83b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-081fe46e-ba7d-4432-a95d-91cc0fced83b
Content-Type: application/json

--- request body ---
{"handle":"qa-1d56dda93dd1","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-081fe46e-ba7d-4432-a95d-91cc0fced83b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-081fe46e-ba7d-4432-a95d-91cc0fced83b"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6861f9e4-162e-437c-bd4a-0728212726d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6861f9e4-162e-437c-bd4a-0728212726d4
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6861f9e4-162e-437c-bd4a-0728212726d4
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
correlation: qa-60aa021b-c457-4e5a-84b9-18e5055c8e92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60aa021b-c457-4e5a-84b9-18e5055c8e92
Content-Type: application/json

--- request body ---
{"handle":"qa-9903d04ca767","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60aa021b-c457-4e5a-84b9-18e5055c8e92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60aa021b-c457-4e5a-84b9-18e5055c8e92"}
```
