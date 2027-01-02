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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-4f3363cf-cf65-4d76-949e-7cdc3a9ba51a` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-9d85dfd0-2e97-4f61-80cc-349beab70939` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-3682050d-2106-4460-a0c2-924bed4153aa` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-c8815bcd-90dd-4fa5-a03f-15dbf3e2ce02` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-5dd504b4-1fb5-42ca-aa66-94ccb96cb848` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-16d432df-b9df-41f4-bb94-37ff58489ce3` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-40acf859-302e-44a4-910a-507ad77917b2` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-e22460e0-a565-400e-ba0f-7bc614b2f1d9` |
| 9 | `GET /v1/credits/balance` | 200 | 8 | `qa-f0783d8e-7749-4db6-b848-0472e0760895` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 14 | `qa-97c092ca-48a3-48ac-a5fa-4a20c26a3cff` |
| 11 | `GET /v1/credits/ledger` | 200 | 17 | `qa-7a2bf9a7-e48d-413d-a08a-77128d03955b` |
| 12 | `POST /v1/auth/token` | 200 | 11 | `qa-07897b4a-57ca-4c70-8b3f-bc69f572c099` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-29c5e244-6d01-4017-979a-a018d225cdca` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-eb9df232-62fe-4a14-a253-6f274918b396` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f2a65577-6caa-4911-adc2-4e84abb1d4d3` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-977b3cf5-c795-4e1c-9699-51897e780f49` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4f3363cf-cf65-4d76-949e-7cdc3a9ba51a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f3363cf-cf65-4d76-949e-7cdc3a9ba51a
Content-Type: application/json

--- request body ---
{"handle":"qa-356746643466","displayName":"QA 356746643466","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f3363cf-cf65-4d76-949e-7cdc3a9ba51a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-356746643466
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48d6ac3c-65c3-443a-b15e-198c226c26fe","handle":"qa-356746643466","displayName":"QA 356746643466","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.810403879Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9d85dfd0-2e97-4f61-80cc-349beab70939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d85dfd0-2e97-4f61-80cc-349beab70939
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2ab76592d6","displayName":"QA 6b2ab76592d6","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d85dfd0-2e97-4f61-80cc-349beab70939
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
Location: /v1/accounts/qa-6b2ab76592d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0959de3c-52fb-442b-920a-0f491b2f7b6a","handle":"qa-6b2ab76592d6","displayName":"QA 6b2ab76592d6","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.845787714Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3682050d-2106-4460-a0c2-924bed4153aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3682050d-2106-4460-a0c2-924bed4153aa
Content-Type: application/json

--- request body ---
{"handle":"qa-356746643466","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3682050d-2106-4460-a0c2-924bed4153aa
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48d6ac3c-65c3-443a-b15e-198c226c26fe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c8815bcd-90dd-4fa5-a03f-15dbf3e2ce02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8815bcd-90dd-4fa5-a03f-15dbf3e2ce02
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b2ab76592d6","subject":"Many messages","message":"1"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8815bcd-90dd-4fa5-a03f-15dbf3e2ce02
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
Location: /v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","subject":"Many messages","status":"open","region":"eu","participants":["qa-356746643466","qa-6b2ab76592d6"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:41.900198876Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages
correlation: qa-5dd504b4-1fb5-42ca-aa66-94ccb96cb848

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dd504b4-1fb5-42ca-aa66-94ccb96cb848
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dd504b4-1fb5-42ca-aa66-94ccb96cb848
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

{"id":"msg_a85cb820-0527-4536-a7c9-d6aa726fd5f2","conversationId":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","sender":"qa-356746643466","body":"2","createdAt":"2027-01-02T09:19:41.925862907Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages
correlation: qa-16d432df-b9df-41f4-bb94-37ff58489ce3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16d432df-b9df-41f4-bb94-37ff58489ce3
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-16d432df-b9df-41f4-bb94-37ff58489ce3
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

{"id":"msg_f01a89fb-91ec-4a3e-b414-694c37c92a12","conversationId":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","sender":"qa-356746643466","body":"3","createdAt":"2027-01-02T09:19:41.948147035Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages
correlation: qa-40acf859-302e-44a4-910a-507ad77917b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40acf859-302e-44a4-910a-507ad77917b2
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-40acf859-302e-44a4-910a-507ad77917b2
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

{"id":"msg_bf14b69f-d709-4a7c-b17d-cb8c1c92c6d9","conversationId":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","sender":"qa-356746643466","body":"4","createdAt":"2027-01-02T09:19:41.966723580Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages
correlation: qa-e22460e0-a565-400e-ba0f-7bc614b2f1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e22460e0-a565-400e-ba0f-7bc614b2f1d9
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e22460e0-a565-400e-ba0f-7bc614b2f1d9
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

{"id":"msg_76899531-19ff-4c54-a8d1-866107c167de","conversationId":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","sender":"qa-356746643466","body":"5","createdAt":"2027-01-02T09:19:41.986693476Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-f0783d8e-7749-4db6-b848-0472e0760895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0783d8e-7749-4db6-b848-0472e0760895
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0783d8e-7749-4db6-b848-0472e0760895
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

{"balance":0,"currency":"credits","accountId":"acc_48d6ac3c-65c3-443a-b15e-198c226c26fe"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages
correlation: qa-97c092ca-48a3-48ac-a5fa-4a20c26a3cff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c092ca-48a3-48ac-a5fa-4a20c26a3cff
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97c092ca-48a3-48ac-a5fa-4a20c26a3cff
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4/messages","correlationId":"qa-97c092ca-48a3-48ac-a5fa-4a20c26a3cff"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7a2bf9a7-e48d-413d-a08a-77128d03955b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a2bf9a7-e48d-413d-a08a-77128d03955b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a2bf9a7-e48d-413d-a08a-77128d03955b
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

{"items":[{"id":"led_d3e16656-98a6-47e4-bcf2-031e13d0f54b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:19:41.810422401Z"},{"id":"led_91705ec1-f283-459a-b5c3-2f32eee4830e","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_1a4dc724-6772-4a09-bafa-3ff2e800a7a4","createdAt":"2027-01-02T09:19:41.900184490Z"},{"id":"led_f3ccc5be-8433-42b6-922f-87a214a19750","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_a85cb820-0527-4536-a7c9-d6aa726fd5f2","createdAt":"2027-01-02T09:19:41.925835235Z"},{"id":"led_f0427312-740d-4e80-8e73-372c86323357","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_f01a89fb-91ec-4a3e-b414-694c37c92a12","createdAt":"2027-01-02T09:19:41.948120351Z"},{"id":"led_c1fbf104-2d55-4ac9-908a-bbd20bd25c41","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_bf14b69f-d709-4a7c-b17d-cb8c1c92c6d9","createdAt":"2027-01-02T09:19:41.966699142Z"},{"id":"led_9a48fe09-991b-40a9-960a-6508e0222770","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_76899531-19ff-4c54-a8d1-866107c167de","createdAt":"2027-01-02T09:19:41.986659356Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-07897b4a-57ca-4c70-8b3f-bc69f572c099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07897b4a-57ca-4c70-8b3f-bc69f572c099
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2ab76592d6","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-07897b4a-57ca-4c70-8b3f-bc69f572c099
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0959de3c-52fb-442b-920a-0f491b2f7b6a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29c5e244-6d01-4017-979a-a018d225cdca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29c5e244-6d01-4017-979a-a018d225cdca
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29c5e244-6d01-4017-979a-a018d225cdca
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
correlation: qa-eb9df232-62fe-4a14-a253-6f274918b396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb9df232-62fe-4a14-a253-6f274918b396
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2ab76592d6","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb9df232-62fe-4a14-a253-6f274918b396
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb9df232-62fe-4a14-a253-6f274918b396"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2a65577-6caa-4911-adc2-4e84abb1d4d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a65577-6caa-4911-adc2-4e84abb1d4d3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2a65577-6caa-4911-adc2-4e84abb1d4d3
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
correlation: qa-977b3cf5-c795-4e1c-9699-51897e780f49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-977b3cf5-c795-4e1c-9699-51897e780f49
Content-Type: application/json

--- request body ---
{"handle":"qa-356746643466","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-977b3cf5-c795-4e1c-9699-51897e780f49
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-977b3cf5-c795-4e1c-9699-51897e780f49"}
```
