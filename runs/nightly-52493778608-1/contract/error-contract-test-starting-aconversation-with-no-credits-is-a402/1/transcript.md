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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-9e43711d-6b80-44e7-8224-b37cc9ae6b99` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-0489ec6d-d1d3-4382-bdbd-4ef84fbb0550` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-729732be-99f9-4fa9-8aa8-6e353824c783` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-592c2aaa-b7d8-4ced-a2cf-c54906470a1c` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 27 | `qa-e76a494a-3303-42fd-bfdd-961d18970fee` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-ca6039c8-d56b-4164-b819-00ea2e241964` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-08cc3731-2c07-4d06-a9c5-09059d67d96a` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-6ada5b3a-16d7-4b00-b6a6-aa7a4cc12941` |
| 9 | `GET /v1/credits/balance` | 200 | 15 | `qa-61aa7fca-d830-4f4a-bf47-b211e09c1a64` |
| 10 | `POST /v1/conversations` | 402 | 17 | `qa-ad6b54c6-4c54-4011-98c5-cbacabb816b2` |
| 11 | `GET /v1/credits/ledger` | 200 | 40 | `qa-b9597983-a51c-471d-a63f-7423d749c6b6` |
| 12 | `POST /v1/auth/token` | 200 | 31 | `qa-643f911d-f5df-4d40-b280-0cd0254c903c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d1822961-51ee-4c67-a999-797f6e0fc125` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-d47e3198-23f3-490c-9c21-03e3b1ef8c37` |
| 15 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-38e05875-0a9a-42d1-87e8-d91f098ec436` |
| 16 | `POST /v1/auth/token` | 401 | 28 | `qa-c27fe874-3c43-4192-b751-f0f0fc221cba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e43711d-6b80-44e7-8224-b37cc9ae6b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e43711d-6b80-44e7-8224-b37cc9ae6b99
Content-Type: application/json

--- request body ---
{"handle":"qa-916c6c7ef29e","displayName":"QA 916c6c7ef29e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e43711d-6b80-44e7-8224-b37cc9ae6b99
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
Location: /v1/accounts/qa-916c6c7ef29e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a8faccb-20cd-41f3-a284-af57cafe3048","handle":"qa-916c6c7ef29e","displayName":"QA 916c6c7ef29e","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.050178709Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0489ec6d-d1d3-4382-bdbd-4ef84fbb0550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0489ec6d-d1d3-4382-bdbd-4ef84fbb0550
Content-Type: application/json

--- request body ---
{"handle":"qa-e20af23c2360","displayName":"QA e20af23c2360","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0489ec6d-d1d3-4382-bdbd-4ef84fbb0550
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Location: /v1/accounts/qa-e20af23c2360
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ba5b49c-4cb3-4bcc-88ce-24ea78e3e8d6","handle":"qa-e20af23c2360","displayName":"QA e20af23c2360","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.094374265Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-729732be-99f9-4fa9-8aa8-6e353824c783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-729732be-99f9-4fa9-8aa8-6e353824c783
Content-Type: application/json

--- request body ---
{"handle":"qa-916c6c7ef29e","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-729732be-99f9-4fa9-8aa8-6e353824c783
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a8faccb-20cd-41f3-a284-af57cafe3048"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-592c2aaa-b7d8-4ced-a2cf-c54906470a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592c2aaa-b7d8-4ced-a2cf-c54906470a1c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e20af23c2360","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-592c2aaa-b7d8-4ced-a2cf-c54906470a1c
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
Location: /v1/conversations/cnv_6fb6406c-a03f-493d-949b-fa2005217883
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","subject":"Error contract","status":"open","region":"eu","participants":["qa-916c6c7ef29e","qa-e20af23c2360"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.175722648Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6fb6406c-a03f-493d-949b-fa2005217883/messages
correlation: qa-e76a494a-3303-42fd-bfdd-961d18970fee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e76a494a-3303-42fd-bfdd-961d18970fee
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e76a494a-3303-42fd-bfdd-961d18970fee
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

{"id":"msg_2bd5c8e6-e70b-4259-990b-bbf562ddcc32","conversationId":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","sender":"qa-916c6c7ef29e","body":"2","createdAt":"2026-12-29T09:44:23.208099953Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_6fb6406c-a03f-493d-949b-fa2005217883/messages
correlation: qa-ca6039c8-d56b-4164-b819-00ea2e241964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca6039c8-d56b-4164-b819-00ea2e241964
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca6039c8-d56b-4164-b819-00ea2e241964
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

{"id":"msg_18d4d193-86d1-418a-a4b4-aadcaf6b9e6f","conversationId":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","sender":"qa-916c6c7ef29e","body":"3","createdAt":"2026-12-29T09:44:23.272228452Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6fb6406c-a03f-493d-949b-fa2005217883/messages
correlation: qa-08cc3731-2c07-4d06-a9c5-09059d67d96a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08cc3731-2c07-4d06-a9c5-09059d67d96a
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08cc3731-2c07-4d06-a9c5-09059d67d96a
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

{"id":"msg_feef16e2-2b5d-4302-ac2d-e10b78e9afc6","conversationId":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","sender":"qa-916c6c7ef29e","body":"4","createdAt":"2026-12-29T09:44:23.281580247Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_6fb6406c-a03f-493d-949b-fa2005217883/messages
correlation: qa-6ada5b3a-16d7-4b00-b6a6-aa7a4cc12941

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ada5b3a-16d7-4b00-b6a6-aa7a4cc12941
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ada5b3a-16d7-4b00-b6a6-aa7a4cc12941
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

{"id":"msg_4c6a8d0a-ad11-40a0-a597-796f144138e0","conversationId":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","sender":"qa-916c6c7ef29e","body":"5","createdAt":"2026-12-29T09:44:23.292177774Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-61aa7fca-d830-4f4a-bf47-b211e09c1a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61aa7fca-d830-4f4a-bf47-b211e09c1a64
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-61aa7fca-d830-4f4a-bf47-b211e09c1a64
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

{"balance":0,"currency":"credits","accountId":"acc_4a8faccb-20cd-41f3-a284-af57cafe3048"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-ad6b54c6-4c54-4011-98c5-cbacabb816b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad6b54c6-4c54-4011-98c5-cbacabb816b2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e20af23c2360","subject":"One more","message":"Hi"}

--- response: 402 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad6b54c6-4c54-4011-98c5-cbacabb816b2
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-ad6b54c6-4c54-4011-98c5-cbacabb816b2"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b9597983-a51c-471d-a63f-7423d749c6b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9597983-a51c-471d-a63f-7423d749c6b6
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9597983-a51c-471d-a63f-7423d749c6b6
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

{"items":[{"id":"led_5220cb5b-2b0a-495a-a8d6-1af28a2ed6cd","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:23.050189188Z"},{"id":"led_82cdc8e3-79d9-4545-b716-c5ed374bfaf9","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_6fb6406c-a03f-493d-949b-fa2005217883","createdAt":"2026-12-29T09:44:23.175710941Z"},{"id":"led_3ad022e0-e275-44ee-b341-5a9808a0067c","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_2bd5c8e6-e70b-4259-990b-bbf562ddcc32","createdAt":"2026-12-29T09:44:23.208082185Z"},{"id":"led_98ba446a-98be-4bec-9d3e-e67a0782adfe","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_18d4d193-86d1-418a-a4b4-aadcaf6b9e6f","createdAt":"2026-12-29T09:44:23.272219229Z"},{"id":"led_e004d954-d669-4adb-a03b-b3e6cfa8ef50","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_feef16e2-2b5d-4302-ac2d-e10b78e9afc6","createdAt":"2026-12-29T09:44:23.281570380Z"},{"id":"led_d646637f-15f7-4e84-85d8-4b44688ed030","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_4c6a8d0a-ad11-40a0-a597-796f144138e0","createdAt":"2026-12-29T09:44:23.292166551Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-643f911d-f5df-4d40-b280-0cd0254c903c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-643f911d-f5df-4d40-b280-0cd0254c903c
Content-Type: application/json

--- request body ---
{"handle":"qa-e20af23c2360","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-643f911d-f5df-4d40-b280-0cd0254c903c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ba5b49c-4cb3-4bcc-88ce-24ea78e3e8d6"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1822961-51ee-4c67-a999-797f6e0fc125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1822961-51ee-4c67-a999-797f6e0fc125
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1822961-51ee-4c67-a999-797f6e0fc125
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
correlation: qa-d47e3198-23f3-490c-9c21-03e3b1ef8c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d47e3198-23f3-490c-9c21-03e3b1ef8c37
Content-Type: application/json

--- request body ---
{"handle":"qa-e20af23c2360","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d47e3198-23f3-490c-9c21-03e3b1ef8c37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d47e3198-23f3-490c-9c21-03e3b1ef8c37"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38e05875-0a9a-42d1-87e8-d91f098ec436

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38e05875-0a9a-42d1-87e8-d91f098ec436
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38e05875-0a9a-42d1-87e8-d91f098ec436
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
correlation: qa-c27fe874-3c43-4192-b751-f0f0fc221cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27fe874-3c43-4192-b751-f0f0fc221cba
Content-Type: application/json

--- request body ---
{"handle":"qa-916c6c7ef29e","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c27fe874-3c43-4192-b751-f0f0fc221cba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c27fe874-3c43-4192-b751-f0f0fc221cba"}
```
