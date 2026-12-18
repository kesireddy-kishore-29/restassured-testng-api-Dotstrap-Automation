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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-62920c39-52b7-4eea-aaff-dd7c2580cd8b` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-8e824607-a3f8-4680-9c82-fe1ad19ef2fc` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-d54711fc-43f4-4cdc-90dd-b852c9159660` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-66e04c8c-f4ac-4ef0-a215-c390783f75a8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-4b329384-08a3-4e02-978b-c25161e5450b` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-39cb6c26-cd52-42c7-90a6-2859ebab8ea1` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 27 | `qa-56eabb0b-67e3-4e8a-acc1-add019a3de47` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-154f039b-5557-42a9-8520-0a3a86410546` |
| 9 | `GET /v1/credits/balance` | 200 | 9 | `qa-39a4c976-4ed3-4adb-a1e3-10db67415e99` |
| 10 | `POST /v1/conversations` | 402 | 12 | `qa-400efc42-60d6-4873-ab2d-7181d6ddd9fa` |
| 11 | `GET /v1/credits/ledger` | 200 | 13 | `qa-8b7335da-d639-4f1d-8bcf-5c33b27a6fe6` |
| 12 | `POST /v1/auth/token` | 200 | 16 | `qa-14a31a6f-3490-4d26-81f3-55a2729589b8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-328f1bec-1e9c-4926-a07f-2b6d6193d913` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-a3597770-d4a2-4f79-9f64-a82c86d9816c` |
| 15 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-a41529ad-e1f3-4adb-a4ef-90284bb78f4c` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-e84540f8-c780-46bf-b028-c8f477024c3b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62920c39-52b7-4eea-aaff-dd7c2580cd8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62920c39-52b7-4eea-aaff-dd7c2580cd8b
Content-Type: application/json

--- request body ---
{"handle":"qa-5d9eeeb006b4","displayName":"QA 5d9eeeb006b4","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-62920c39-52b7-4eea-aaff-dd7c2580cd8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Location: /v1/accounts/qa-5d9eeeb006b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_054033e8-9e06-47d7-9863-926cc019f940","handle":"qa-5d9eeeb006b4","displayName":"QA 5d9eeeb006b4","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.282144382Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8e824607-a3f8-4680-9c82-fe1ad19ef2fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e824607-a3f8-4680-9c82-fe1ad19ef2fc
Content-Type: application/json

--- request body ---
{"handle":"qa-004b85173340","displayName":"QA 004b85173340","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e824607-a3f8-4680-9c82-fe1ad19ef2fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Location: /v1/accounts/qa-004b85173340
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3082e1e-cee4-496a-8093-3bd5b281d847","handle":"qa-004b85173340","displayName":"QA 004b85173340","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.360733065Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d54711fc-43f4-4cdc-90dd-b852c9159660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d54711fc-43f4-4cdc-90dd-b852c9159660
Content-Type: application/json

--- request body ---
{"handle":"qa-5d9eeeb006b4","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d54711fc-43f4-4cdc-90dd-b852c9159660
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_054033e8-9e06-47d7-9863-926cc019f940"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-66e04c8c-f4ac-4ef0-a215-c390783f75a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66e04c8c-f4ac-4ef0-a215-c390783f75a8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-004b85173340","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-66e04c8c-f4ac-4ef0-a215-c390783f75a8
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
Location: /v1/conversations/cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","subject":"Error contract","status":"open","region":"eu","participants":["qa-5d9eeeb006b4","qa-004b85173340"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.466904004Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43/messages
correlation: qa-4b329384-08a3-4e02-978b-c25161e5450b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b329384-08a3-4e02-978b-c25161e5450b
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b329384-08a3-4e02-978b-c25161e5450b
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

{"id":"msg_66ecf8fb-231a-4f41-bed5-693c129e909c","conversationId":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","sender":"qa-5d9eeeb006b4","body":"2","createdAt":"2026-12-15T21:50:32.515827827Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43/messages
correlation: qa-39cb6c26-cd52-42c7-90a6-2859ebab8ea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39cb6c26-cd52-42c7-90a6-2859ebab8ea1
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-39cb6c26-cd52-42c7-90a6-2859ebab8ea1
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

{"id":"msg_45171ad2-1c83-4493-a3fe-7d0f02713d23","conversationId":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","sender":"qa-5d9eeeb006b4","body":"3","createdAt":"2026-12-15T21:50:32.547815289Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43/messages
correlation: qa-56eabb0b-67e3-4e8a-acc1-add019a3de47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56eabb0b-67e3-4e8a-acc1-add019a3de47
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-56eabb0b-67e3-4e8a-acc1-add019a3de47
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

{"id":"msg_735ab21f-09b2-4e39-bd4d-217a8d4599f0","conversationId":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","sender":"qa-5d9eeeb006b4","body":"4","createdAt":"2026-12-15T21:50:32.589463921Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43/messages
correlation: qa-154f039b-5557-42a9-8520-0a3a86410546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-154f039b-5557-42a9-8520-0a3a86410546
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-154f039b-5557-42a9-8520-0a3a86410546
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

{"id":"msg_feed38d2-d94d-4875-98e9-2b4fd0813c94","conversationId":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","sender":"qa-5d9eeeb006b4","body":"5","createdAt":"2026-12-15T21:50:32.626182310Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-39a4c976-4ed3-4adb-a1e3-10db67415e99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a4c976-4ed3-4adb-a1e3-10db67415e99
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-39a4c976-4ed3-4adb-a1e3-10db67415e99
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

{"balance":0,"currency":"credits","accountId":"acc_054033e8-9e06-47d7-9863-926cc019f940"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-400efc42-60d6-4873-ab2d-7181d6ddd9fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-400efc42-60d6-4873-ab2d-7181d6ddd9fa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-004b85173340","subject":"One more","message":"Hi"}

--- response: 402 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-400efc42-60d6-4873-ab2d-7181d6ddd9fa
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-400efc42-60d6-4873-ab2d-7181d6ddd9fa"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8b7335da-d639-4f1d-8bcf-5c33b27a6fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b7335da-d639-4f1d-8bcf-5c33b27a6fe6
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b7335da-d639-4f1d-8bcf-5c33b27a6fe6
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

{"items":[{"id":"led_f5a255a2-d66b-482a-9112-7c6fe541a948","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:32.282153920Z"},{"id":"led_8fce31e6-93d6-4933-80c8-34ccc6cb86c2","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ec754aa9-df1c-492e-bf8b-8ba97728fe43","createdAt":"2026-12-15T21:50:32.466892830Z"},{"id":"led_192a7e7c-134b-47f9-a049-329284bc07a8","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_66ecf8fb-231a-4f41-bed5-693c129e909c","createdAt":"2026-12-15T21:50:32.515818200Z"},{"id":"led_e08d63bb-a54d-4abe-98cb-1cc59cdfd6d4","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_45171ad2-1c83-4493-a3fe-7d0f02713d23","createdAt":"2026-12-15T21:50:32.547805361Z"},{"id":"led_ef24da49-cdf2-4450-b7d1-36e46fde58d1","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_735ab21f-09b2-4e39-bd4d-217a8d4599f0","createdAt":"2026-12-15T21:50:32.589448280Z"},{"id":"led_4082c031-ed11-4f6b-abcd-6ada14e1a21e","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_feed38d2-d94d-4875-98e9-2b4fd0813c94","createdAt":"2026-12-15T21:50:32.626175136Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-14a31a6f-3490-4d26-81f3-55a2729589b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a31a6f-3490-4d26-81f3-55a2729589b8
Content-Type: application/json

--- request body ---
{"handle":"qa-004b85173340","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a31a6f-3490-4d26-81f3-55a2729589b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3082e1e-cee4-496a-8093-3bd5b281d847"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-328f1bec-1e9c-4926-a07f-2b6d6193d913

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-328f1bec-1e9c-4926-a07f-2b6d6193d913
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-328f1bec-1e9c-4926-a07f-2b6d6193d913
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
correlation: qa-a3597770-d4a2-4f79-9f64-a82c86d9816c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3597770-d4a2-4f79-9f64-a82c86d9816c
Content-Type: application/json

--- request body ---
{"handle":"qa-004b85173340","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3597770-d4a2-4f79-9f64-a82c86d9816c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3597770-d4a2-4f79-9f64-a82c86d9816c"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a41529ad-e1f3-4adb-a4ef-90284bb78f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a41529ad-e1f3-4adb-a4ef-90284bb78f4c
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a41529ad-e1f3-4adb-a4ef-90284bb78f4c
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
correlation: qa-e84540f8-c780-46bf-b028-c8f477024c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84540f8-c780-46bf-b028-c8f477024c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-5d9eeeb006b4","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e84540f8-c780-46bf-b028-c8f477024c3b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e84540f8-c780-46bf-b028-c8f477024c3b"}
```
