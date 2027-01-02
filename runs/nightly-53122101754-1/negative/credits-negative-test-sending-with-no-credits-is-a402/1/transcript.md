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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-c6987c75-e5ea-4993-8d11-43f8b54cb7a0` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-2587c0f8-1775-4ce7-a427-b5aa2d3d2daa` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-6bf16166-ac7c-453b-86bd-e9affecb6806` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-63e15fe7-ce2f-4ed9-882a-4e3fec0b244b` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-0a0aa770-03ca-4ff9-8bbf-6c450479dbaa` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-a5e8cac7-b796-44fe-b4ee-3931cc2f2c21` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-f737265d-84be-4c02-9b3b-e6b1ce5d1668` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-b29d429e-2eb9-4255-8636-92eec3a79a93` |
| 9 | `GET /v1/credits/balance` | 200 | 7 | `qa-6de872a0-1f09-45d0-8e1d-e9039f825423` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 13 | `qa-a54c94ef-f9e4-4514-87c1-5c5b22472aba` |
| 11 | `GET /v1/credits/ledger` | 200 | 15 | `qa-f0bf05b5-e8c9-4ed7-acb2-19b8a24124fa` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-32413945-2f9b-4c1a-a143-cb99f7a78c57` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a68ce5cd-c92c-4412-bafc-7ae0c3262d43` |
| 14 | `POST /v1/auth/token` | 401 | 4 | `qa-3985a4c0-418c-4519-8f34-c70201543b31` |
| 15 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-562c9bc4-2e6f-42c1-a5fc-4343ddf2aa68` |
| 16 | `POST /v1/auth/token` | 401 | 4 | `qa-3b9bca89-83f3-492c-8a9a-abdf4b35048a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c6987c75-e5ea-4993-8d11-43f8b54cb7a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6987c75-e5ea-4993-8d11-43f8b54cb7a0
Content-Type: application/json

--- request body ---
{"handle":"qa-12b80ad37123","displayName":"QA 12b80ad37123","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6987c75-e5ea-4993-8d11-43f8b54cb7a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-12b80ad37123
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc4cca64-2094-4acc-90db-48fa01c923ad","handle":"qa-12b80ad37123","displayName":"QA 12b80ad37123","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.899895474Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2587c0f8-1775-4ce7-a427-b5aa2d3d2daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2587c0f8-1775-4ce7-a427-b5aa2d3d2daa
Content-Type: application/json

--- request body ---
{"handle":"qa-36a39d7d4fce","displayName":"QA 36a39d7d4fce","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2587c0f8-1775-4ce7-a427-b5aa2d3d2daa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-36a39d7d4fce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_506be986-bf49-42e5-8c25-5f54fc836aaf","handle":"qa-36a39d7d4fce","displayName":"QA 36a39d7d4fce","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.940738716Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6bf16166-ac7c-453b-86bd-e9affecb6806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bf16166-ac7c-453b-86bd-e9affecb6806
Content-Type: application/json

--- request body ---
{"handle":"qa-12b80ad37123","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bf16166-ac7c-453b-86bd-e9affecb6806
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc4cca64-2094-4acc-90db-48fa01c923ad"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-63e15fe7-ce2f-4ed9-882a-4e3fec0b244b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63e15fe7-ce2f-4ed9-882a-4e3fec0b244b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-36a39d7d4fce","subject":"Many messages","message":"1"}

--- response: 201 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-63e15fe7-ce2f-4ed9-882a-4e3fec0b244b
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
Location: /v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","subject":"Many messages","status":"open","region":"eu","participants":["qa-12b80ad37123","qa-36a39d7d4fce"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.015594105Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages
correlation: qa-0a0aa770-03ca-4ff9-8bbf-6c450479dbaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a0aa770-03ca-4ff9-8bbf-6c450479dbaa
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a0aa770-03ca-4ff9-8bbf-6c450479dbaa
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

{"id":"msg_829a53dc-139d-4109-9639-9f91e61a05a3","conversationId":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","sender":"qa-12b80ad37123","body":"2","createdAt":"2027-01-01T09:55:08.050576350Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages
correlation: qa-a5e8cac7-b796-44fe-b4ee-3931cc2f2c21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5e8cac7-b796-44fe-b4ee-3931cc2f2c21
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5e8cac7-b796-44fe-b4ee-3931cc2f2c21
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

{"id":"msg_6c68422c-a011-41ce-a19d-75e9b56dc85a","conversationId":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","sender":"qa-12b80ad37123","body":"3","createdAt":"2027-01-01T09:55:08.073697904Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages
correlation: qa-f737265d-84be-4c02-9b3b-e6b1ce5d1668

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f737265d-84be-4c02-9b3b-e6b1ce5d1668
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f737265d-84be-4c02-9b3b-e6b1ce5d1668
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

{"id":"msg_ef779dd6-0ff4-42ed-aded-93eb48f5f29b","conversationId":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","sender":"qa-12b80ad37123","body":"4","createdAt":"2027-01-01T09:55:08.095515466Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages
correlation: qa-b29d429e-2eb9-4255-8636-92eec3a79a93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b29d429e-2eb9-4255-8636-92eec3a79a93
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b29d429e-2eb9-4255-8636-92eec3a79a93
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

{"id":"msg_129f9711-05bd-4f3f-97e4-c55b14c77288","conversationId":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","sender":"qa-12b80ad37123","body":"5","createdAt":"2027-01-01T09:55:08.114957645Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-6de872a0-1f09-45d0-8e1d-e9039f825423

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de872a0-1f09-45d0-8e1d-e9039f825423
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6de872a0-1f09-45d0-8e1d-e9039f825423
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

{"balance":0,"currency":"credits","accountId":"acc_bc4cca64-2094-4acc-90db-48fa01c923ad"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages
correlation: qa-a54c94ef-f9e4-4514-87c1-5c5b22472aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54c94ef-f9e4-4514-87c1-5c5b22472aba
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a54c94ef-f9e4-4514-87c1-5c5b22472aba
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_dbb952e6-c430-47a5-b244-0688fea1e48e/messages","correlationId":"qa-a54c94ef-f9e4-4514-87c1-5c5b22472aba"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f0bf05b5-e8c9-4ed7-acb2-19b8a24124fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0bf05b5-e8c9-4ed7-acb2-19b8a24124fa
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0bf05b5-e8c9-4ed7-acb2-19b8a24124fa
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

{"items":[{"id":"led_76a58022-3d97-400e-bade-f53ad5047644","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:07.899901162Z"},{"id":"led_7059a488-ec00-4c17-9932-b466881a1405","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_dbb952e6-c430-47a5-b244-0688fea1e48e","createdAt":"2027-01-01T09:55:08.015555868Z"},{"id":"led_4c5f62f8-35bd-442d-8d8d-0df2e21eafb7","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_829a53dc-139d-4109-9639-9f91e61a05a3","createdAt":"2027-01-01T09:55:08.050545434Z"},{"id":"led_6ae360d4-1ced-4088-b90c-f96fabd293b0","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_6c68422c-a011-41ce-a19d-75e9b56dc85a","createdAt":"2027-01-01T09:55:08.073668620Z"},{"id":"led_d36aee75-edeb-4d82-9634-6fd0b868dda2","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_ef779dd6-0ff4-42ed-aded-93eb48f5f29b","createdAt":"2027-01-01T09:55:08.095489307Z"},{"id":"led_a8859e6c-c405-46c5-afba-a18c2d0cc23e","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_129f9711-05bd-4f3f-97e4-c55b14c77288","createdAt":"2027-01-01T09:55:08.114914030Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-32413945-2f9b-4c1a-a143-cb99f7a78c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32413945-2f9b-4c1a-a143-cb99f7a78c57
Content-Type: application/json

--- request body ---
{"handle":"qa-36a39d7d4fce","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-32413945-2f9b-4c1a-a143-cb99f7a78c57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_506be986-bf49-42e5-8c25-5f54fc836aaf"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a68ce5cd-c92c-4412-bafc-7ae0c3262d43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68ce5cd-c92c-4412-bafc-7ae0c3262d43
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a68ce5cd-c92c-4412-bafc-7ae0c3262d43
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
correlation: qa-3985a4c0-418c-4519-8f34-c70201543b31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3985a4c0-418c-4519-8f34-c70201543b31
Content-Type: application/json

--- request body ---
{"handle":"qa-36a39d7d4fce","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3985a4c0-418c-4519-8f34-c70201543b31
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3985a4c0-418c-4519-8f34-c70201543b31"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-562c9bc4-2e6f-42c1-a5fc-4343ddf2aa68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-562c9bc4-2e6f-42c1-a5fc-4343ddf2aa68
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-562c9bc4-2e6f-42c1-a5fc-4343ddf2aa68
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
correlation: qa-3b9bca89-83f3-492c-8a9a-abdf4b35048a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b9bca89-83f3-492c-8a9a-abdf4b35048a
Content-Type: application/json

--- request body ---
{"handle":"qa-12b80ad37123","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b9bca89-83f3-492c-8a9a-abdf4b35048a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b9bca89-83f3-492c-8a9a-abdf4b35048a"}
```
