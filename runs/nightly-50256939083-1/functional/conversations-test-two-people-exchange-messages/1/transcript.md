# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-ecb9caa0-70a1-4241-8843-c4c1928edf4c` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-98308324-f86c-43c6-a803-2b7bab85c382` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-adc8a261-a1d3-4139-9573-abe36163e864` |
| 4 | `POST /v1/conversations` | 201 | 66 | `qa-3e0c61f9-229f-4f3a-bfc3-e7b00fb0bb00` |
| 5 | `POST /v1/auth/token` | 200 | 21 | `qa-22683357-dce3-40a7-9aab-7049eb7befc9` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-bec38ed3-39eb-4450-b215-09f86d88ad87` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 21 | `qa-299f4bb2-1109-4e66-923a-b07becb098f6` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e7f251a8-e40b-482e-a4e0-1ff057c939fa` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-a5c83a3a-03a1-4ebb-9478-2b50cb749901` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e2377773-cce3-4f4d-9c00-b01819320ad3` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-70b5a997-8902-43c4-a295-06ce3dfc4852` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ecb9caa0-70a1-4241-8843-c4c1928edf4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecb9caa0-70a1-4241-8843-c4c1928edf4c
Content-Type: application/json

--- request body ---
{"handle":"qa-3550efe973d6","displayName":"QA 3550efe973d6","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecb9caa0-70a1-4241-8843-c4c1928edf4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-3550efe973d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6c8c493-42fe-4364-b7a8-08b67c68f367","handle":"qa-3550efe973d6","displayName":"QA 3550efe973d6","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.372226258Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-98308324-f86c-43c6-a803-2b7bab85c382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98308324-f86c-43c6-a803-2b7bab85c382
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5a827cd28a","displayName":"QA 6a5a827cd28a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-98308324-f86c-43c6-a803-2b7bab85c382
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-6a5a827cd28a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_189867bc-6998-4f98-8431-b649a8298579","handle":"qa-6a5a827cd28a","displayName":"QA 6a5a827cd28a","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.719181836Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-adc8a261-a1d3-4139-9573-abe36163e864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adc8a261-a1d3-4139-9573-abe36163e864
Content-Type: application/json

--- request body ---
{"handle":"qa-3550efe973d6","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-adc8a261-a1d3-4139-9573-abe36163e864
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6c8c493-42fe-4364-b7a8-08b67c68f367"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3e0c61f9-229f-4f3a-bfc3-e7b00fb0bb00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0c61f9-229f-4f3a-bfc3-e7b00fb0bb00
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6a5a827cd28a","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 66 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e0c61f9-229f-4f3a-bfc3-e7b00fb0bb00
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
Location: /v1/conversations/cnv_300d4333-5e29-404d-91d8-3e713e74b10f
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_300d4333-5e29-404d-91d8-3e713e74b10f","subject":"Lunch?","status":"open","region":"eu","participants":["qa-3550efe973d6","qa-6a5a827cd28a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:27:54.834715980Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-22683357-dce3-40a7-9aab-7049eb7befc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22683357-dce3-40a7-9aab-7049eb7befc9
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5a827cd28a","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-22683357-dce3-40a7-9aab-7049eb7befc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_189867bc-6998-4f98-8431-b649a8298579"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_300d4333-5e29-404d-91d8-3e713e74b10f/messages
correlation: qa-bec38ed3-39eb-4450-b215-09f86d88ad87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec38ed3-39eb-4450-b215-09f86d88ad87
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-bec38ed3-39eb-4450-b215-09f86d88ad87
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
Content-Length: 203

{"id":"msg_60a6d901-a57b-40ed-9227-d71172124f1f","conversationId":"cnv_300d4333-5e29-404d-91d8-3e713e74b10f","sender":"qa-6a5a827cd28a","body":"Friday works","createdAt":"2026-12-18T08:27:54.970060468Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_300d4333-5e29-404d-91d8-3e713e74b10f/messages
correlation: qa-299f4bb2-1109-4e66-923a-b07becb098f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299f4bb2-1109-4e66-923a-b07becb098f6
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-299f4bb2-1109-4e66-923a-b07becb098f6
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
Content-Length: 432

{"items":[{"id":"msg_bef12c19-f5c4-4988-8898-c264a5971080","conversationId":"cnv_300d4333-5e29-404d-91d8-3e713e74b10f","sender":"qa-3550efe973d6","body":"Free on Friday?","createdAt":"2026-12-18T08:27:54.839477893Z"},{"id":"msg_60a6d901-a57b-40ed-9227-d71172124f1f","conversationId":"cnv_300d4333-5e29-404d-91d8-3e713e74b10f","sender":"qa-6a5a827cd28a","body":"Friday works","createdAt":"2026-12-18T08:27:54.970060468Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7f251a8-e40b-482e-a4e0-1ff057c939fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f251a8-e40b-482e-a4e0-1ff057c939fa
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7f251a8-e40b-482e-a4e0-1ff057c939fa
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
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a5c83a3a-03a1-4ebb-9478-2b50cb749901

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5c83a3a-03a1-4ebb-9478-2b50cb749901
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5a827cd28a","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5c83a3a-03a1-4ebb-9478-2b50cb749901
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5c83a3a-03a1-4ebb-9478-2b50cb749901"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e2377773-cce3-4f4d-9c00-b01819320ad3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2377773-cce3-4f4d-9c00-b01819320ad3
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e2377773-cce3-4f4d-9c00-b01819320ad3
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-70b5a997-8902-43c4-a295-06ce3dfc4852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70b5a997-8902-43c4-a295-06ce3dfc4852
Content-Type: application/json

--- request body ---
{"handle":"qa-3550efe973d6","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70b5a997-8902-43c4-a295-06ce3dfc4852
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70b5a997-8902-43c4-a295-06ce3dfc4852"}
```
