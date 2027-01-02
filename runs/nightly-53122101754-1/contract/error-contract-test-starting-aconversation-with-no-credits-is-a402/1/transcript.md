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
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-8da1e6da-002d-4a41-9c65-a02286a17683` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-bb2d766d-b5c3-46e6-946b-544410ec2db8` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-2e69a950-4271-48df-b65f-c4f2854094b2` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-4c310d53-8475-4353-9a04-0aa08855f3c7` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-55f393a0-1f09-4be0-a9b0-2cb0d1f702f2` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-a5b39a7a-e303-4c7e-b001-96a843816d27` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-f404564a-d8fb-4845-9946-8a51565d0a4a` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-a3dc853c-eab0-4585-a6e7-40e0af15f65d` |
| 9 | `GET /v1/credits/balance` | 200 | 20 | `qa-dc213923-8658-40b1-84b7-18dc68053638` |
| 10 | `POST /v1/conversations` | 402 | 25 | `qa-6f455234-79fd-4d06-9fa2-91bb728d5d2d` |
| 11 | `GET /v1/credits/ledger` | 200 | 18 | `qa-22174da0-8c98-4acf-9297-901ee6be1344` |
| 12 | `POST /v1/auth/token` | 200 | 23 | `qa-cacbfb9e-815d-4537-b9c6-69aca3aab274` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-76016b4c-caca-46a2-93af-af0a3d073e4a` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-134853c4-0629-4770-b4af-0961e12107fc` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-2f114f80-3f87-489f-b90c-789edba6559f` |
| 16 | `POST /v1/auth/token` | 401 | 9 | `qa-cd067dc8-e39a-4b14-98bc-b64573e7f4af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8da1e6da-002d-4a41-9c65-a02286a17683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8da1e6da-002d-4a41-9c65-a02286a17683
Content-Type: application/json

--- request body ---
{"handle":"qa-e1777a5938b2","displayName":"QA e1777a5938b2","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8da1e6da-002d-4a41-9c65-a02286a17683
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Location: /v1/accounts/qa-e1777a5938b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94840967-51f8-4867-84ab-dbdb9438c0f3","handle":"qa-e1777a5938b2","displayName":"QA e1777a5938b2","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.730299775Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bb2d766d-b5c3-46e6-946b-544410ec2db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb2d766d-b5c3-46e6-946b-544410ec2db8
Content-Type: application/json

--- request body ---
{"handle":"qa-b3db36cd4328","displayName":"QA b3db36cd4328","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb2d766d-b5c3-46e6-946b-544410ec2db8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Location: /v1/accounts/qa-b3db36cd4328
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15b12c06-6885-4886-ac09-d0b3e8aec2ed","handle":"qa-b3db36cd4328","displayName":"QA b3db36cd4328","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.794826061Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2e69a950-4271-48df-b65f-c4f2854094b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e69a950-4271-48df-b65f-c4f2854094b2
Content-Type: application/json

--- request body ---
{"handle":"qa-e1777a5938b2","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e69a950-4271-48df-b65f-c4f2854094b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94840967-51f8-4867-84ab-dbdb9438c0f3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4c310d53-8475-4353-9a04-0aa08855f3c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c310d53-8475-4353-9a04-0aa08855f3c7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b3db36cd4328","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c310d53-8475-4353-9a04-0aa08855f3c7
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
Location: /v1/conversations/cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1777a5938b2","qa-b3db36cd4328"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.890810492Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b/messages
correlation: qa-55f393a0-1f09-4be0-a9b0-2cb0d1f702f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55f393a0-1f09-4be0-a9b0-2cb0d1f702f2
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-55f393a0-1f09-4be0-a9b0-2cb0d1f702f2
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

{"id":"msg_057543ec-e6eb-490d-a905-87fede069943","conversationId":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","sender":"qa-e1777a5938b2","body":"2","createdAt":"2027-01-01T09:55:11.933810727Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b/messages
correlation: qa-a5b39a7a-e303-4c7e-b001-96a843816d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5b39a7a-e303-4c7e-b001-96a843816d27
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5b39a7a-e303-4c7e-b001-96a843816d27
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

{"id":"msg_e114f54b-7e79-4333-a516-11c5e32d6fe9","conversationId":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","sender":"qa-e1777a5938b2","body":"3","createdAt":"2027-01-01T09:55:11.964058767Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b/messages
correlation: qa-f404564a-d8fb-4845-9946-8a51565d0a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f404564a-d8fb-4845-9946-8a51565d0a4a
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f404564a-d8fb-4845-9946-8a51565d0a4a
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

{"id":"msg_5cfdd0f2-cc88-460d-92dd-d8aa7975b6de","conversationId":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","sender":"qa-e1777a5938b2","body":"4","createdAt":"2027-01-01T09:55:11.987263167Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b/messages
correlation: qa-a3dc853c-eab0-4585-a6e7-40e0af15f65d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3dc853c-eab0-4585-a6e7-40e0af15f65d
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3dc853c-eab0-4585-a6e7-40e0af15f65d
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

{"id":"msg_b8daaa54-5f92-4be4-904e-e3515da379f8","conversationId":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","sender":"qa-e1777a5938b2","body":"5","createdAt":"2027-01-01T09:55:12.009983892Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-dc213923-8658-40b1-84b7-18dc68053638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc213923-8658-40b1-84b7-18dc68053638
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc213923-8658-40b1-84b7-18dc68053638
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

{"balance":0,"currency":"credits","accountId":"acc_94840967-51f8-4867-84ab-dbdb9438c0f3"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-6f455234-79fd-4d06-9fa2-91bb728d5d2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f455234-79fd-4d06-9fa2-91bb728d5d2d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b3db36cd4328","subject":"One more","message":"Hi"}

--- response: 402 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f455234-79fd-4d06-9fa2-91bb728d5d2d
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-6f455234-79fd-4d06-9fa2-91bb728d5d2d"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-22174da0-8c98-4acf-9297-901ee6be1344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22174da0-8c98-4acf-9297-901ee6be1344
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-22174da0-8c98-4acf-9297-901ee6be1344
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

{"items":[{"id":"led_8716ff36-1070-47c6-a625-015e9000f65f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:11.730312889Z"},{"id":"led_1cd84c4d-aaaf-44bc-a0e2-602cd29dee97","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_1ec539d7-9cf3-4ace-947d-6dd525f6c02b","createdAt":"2027-01-01T09:55:11.890798129Z"},{"id":"led_13ae4693-846a-4dd2-9b8d-15306e5f8702","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_057543ec-e6eb-490d-a905-87fede069943","createdAt":"2027-01-01T09:55:11.933795519Z"},{"id":"led_f971c4d2-d844-4d62-aa4f-16ea24e7b1ce","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_e114f54b-7e79-4333-a516-11c5e32d6fe9","createdAt":"2027-01-01T09:55:11.964044491Z"},{"id":"led_90122496-102e-4902-99c1-c42d04cfa481","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_5cfdd0f2-cc88-460d-92dd-d8aa7975b6de","createdAt":"2027-01-01T09:55:11.987252026Z"},{"id":"led_512637d3-4484-492a-81c8-a524d4992305","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_b8daaa54-5f92-4be4-904e-e3515da379f8","createdAt":"2027-01-01T09:55:12.009976087Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-cacbfb9e-815d-4537-b9c6-69aca3aab274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cacbfb9e-815d-4537-b9c6-69aca3aab274
Content-Type: application/json

--- request body ---
{"handle":"qa-b3db36cd4328","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-cacbfb9e-815d-4537-b9c6-69aca3aab274
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15b12c06-6885-4886-ac09-d0b3e8aec2ed"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76016b4c-caca-46a2-93af-af0a3d073e4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76016b4c-caca-46a2-93af-af0a3d073e4a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76016b4c-caca-46a2-93af-af0a3d073e4a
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
correlation: qa-134853c4-0629-4770-b4af-0961e12107fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134853c4-0629-4770-b4af-0961e12107fc
Content-Type: application/json

--- request body ---
{"handle":"qa-b3db36cd4328","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-134853c4-0629-4770-b4af-0961e12107fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-134853c4-0629-4770-b4af-0961e12107fc"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f114f80-3f87-489f-b90c-789edba6559f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f114f80-3f87-489f-b90c-789edba6559f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f114f80-3f87-489f-b90c-789edba6559f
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
correlation: qa-cd067dc8-e39a-4b14-98bc-b64573e7f4af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd067dc8-e39a-4b14-98bc-b64573e7f4af
Content-Type: application/json

--- request body ---
{"handle":"qa-e1777a5938b2","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd067dc8-e39a-4b14-98bc-b64573e7f4af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd067dc8-e39a-4b14-98bc-b64573e7f4af"}
```
