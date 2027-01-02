# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 551 | `qa-f58df5f7-708d-48fe-bc2c-6a9481522b45` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-53751960-f415-4e9b-b1ea-270070b1a026` |
| 3 | `POST /v1/auth/token` | 200 | 95 | `qa-44d482e0-754e-41eb-9118-dd39188530cb` |
| 4 | `POST /v1/conversations` | 201 | 72 | `qa-abd59244-d14a-4723-9636-728418cabdaa` |
| 5 | `POST /v1/accounts` | 400 | 41 | `qa-622dcb2c-c912-45db-9ca1-1836980be6f7` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-f4a78db7-cd70-496f-8c5c-7fb01e0958ba` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-b6db6389-edde-46cb-9198-561d6344de63` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-a46af05f-67b7-40f0-b34c-25e17c688163` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6a0b7d60-d5c9-4a8f-be26-a59e11df63c9` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-28852a24-1c14-4cd5-9203-978e97685445` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f58df5f7-708d-48fe-bc2c-6a9481522b45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f58df5f7-708d-48fe-bc2c-6a9481522b45
Content-Type: application/json

--- request body ---
{"handle":"qa-008a729d9e9b","displayName":"QA 008a729d9e9b","password":"****","region":"eu"}

--- response: 201 in 551 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f58df5f7-708d-48fe-bc2c-6a9481522b45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 11
Location: /v1/accounts/qa-008a729d9e9b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_422c4605-3af9-47e7-ba04-cc48db74407e","handle":"qa-008a729d9e9b","displayName":"QA 008a729d9e9b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.114787348Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53751960-f415-4e9b-b1ea-270070b1a026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53751960-f415-4e9b-b1ea-270070b1a026
Content-Type: application/json

--- request body ---
{"handle":"qa-06ec3a9f6104","displayName":"QA 06ec3a9f6104","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-53751960-f415-4e9b-b1ea-270070b1a026
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-06ec3a9f6104
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32e550be-0514-457a-8a61-02822a177433","handle":"qa-06ec3a9f6104","displayName":"QA 06ec3a9f6104","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.640094733Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-44d482e0-754e-41eb-9118-dd39188530cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44d482e0-754e-41eb-9118-dd39188530cb
Content-Type: application/json

--- request body ---
{"handle":"qa-008a729d9e9b","password":"****"}

--- response: 200 in 95 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-44d482e0-754e-41eb-9118-dd39188530cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_422c4605-3af9-47e7-ba04-cc48db74407e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-abd59244-d14a-4723-9636-728418cabdaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abd59244-d14a-4723-9636-728418cabdaa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-06ec3a9f6104","subject":"Error contract","message":"Hi"}

--- response: 201 in 72 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-abd59244-d14a-4723-9636-728418cabdaa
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
Location: /v1/conversations/cnv_2b5e2e44-229f-431d-acc9-40891cc7850e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b5e2e44-229f-431d-acc9-40891cc7850e","subject":"Error contract","status":"open","region":"eu","participants":["qa-008a729d9e9b","qa-06ec3a9f6104"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.870861432Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-622dcb2c-c912-45db-9ca1-1836980be6f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-622dcb2c-c912-45db-9ca1-1836980be6f7
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-622dcb2c-c912-45db-9ca1-1836980be6f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-622dcb2c-c912-45db-9ca1-1836980be6f7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4a78db7-cd70-496f-8c5c-7fb01e0958ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4a78db7-cd70-496f-8c5c-7fb01e0958ba
Content-Type: application/json

--- request body ---
{"handle":"qa-06ec3a9f6104","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4a78db7-cd70-496f-8c5c-7fb01e0958ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32e550be-0514-457a-8a61-02822a177433"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b6db6389-edde-46cb-9198-561d6344de63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6db6389-edde-46cb-9198-561d6344de63
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b6db6389-edde-46cb-9198-561d6344de63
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-a46af05f-67b7-40f0-b34c-25e17c688163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46af05f-67b7-40f0-b34c-25e17c688163
Content-Type: application/json

--- request body ---
{"handle":"qa-06ec3a9f6104","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a46af05f-67b7-40f0-b34c-25e17c688163
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a46af05f-67b7-40f0-b34c-25e17c688163"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a0b7d60-d5c9-4a8f-be26-a59e11df63c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a0b7d60-d5c9-4a8f-be26-a59e11df63c9
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a0b7d60-d5c9-4a8f-be26-a59e11df63c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-28852a24-1c14-4cd5-9203-978e97685445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28852a24-1c14-4cd5-9203-978e97685445
Content-Type: application/json

--- request body ---
{"handle":"qa-008a729d9e9b","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28852a24-1c14-4cd5-9203-978e97685445
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28852a24-1c14-4cd5-9203-978e97685445"}
```
