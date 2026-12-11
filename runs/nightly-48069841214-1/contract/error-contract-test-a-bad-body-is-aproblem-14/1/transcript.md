# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-3f3ac595-bab1-43d6-8aab-9157c95f8c37` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-75b8b43d-044b-4b06-bf50-38f0ae2169a8` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-4186df60-01a0-425c-927f-84bbc35f5191` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-c5d7323c-17dc-4791-a9c3-33f618109c09` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 25 | `qa-e83b04f4-eb09-4644-82eb-da48d1a51a0f` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-58a94e27-6a48-46f2-96b5-2edcbc76674c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f1bff0bd-033b-4814-9b15-342e827752de` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-1c078a6e-7233-4d1c-9bcc-8fc8faba5d8c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-ac3a8e01-4729-48fa-aee9-7ec75d8b9922` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-f22ba6c6-0f7c-47ed-b78e-9a83cb317e5d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3f3ac595-bab1-43d6-8aab-9157c95f8c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f3ac595-bab1-43d6-8aab-9157c95f8c37
Content-Type: application/json

--- request body ---
{"handle":"qa-474d97e45c26","displayName":"QA 474d97e45c26","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f3ac595-bab1-43d6-8aab-9157c95f8c37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Location: /v1/accounts/qa-474d97e45c26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca484c2f-cb08-408e-839e-77ea94ec1bdd","handle":"qa-474d97e45c26","displayName":"QA 474d97e45c26","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.361056968Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-75b8b43d-044b-4b06-bf50-38f0ae2169a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b8b43d-044b-4b06-bf50-38f0ae2169a8
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5593448f65","displayName":"QA 8e5593448f65","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b8b43d-044b-4b06-bf50-38f0ae2169a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Location: /v1/accounts/qa-8e5593448f65
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe928047-2962-49d4-a923-64f60c151cc1","handle":"qa-8e5593448f65","displayName":"QA 8e5593448f65","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.397303823Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4186df60-01a0-425c-927f-84bbc35f5191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4186df60-01a0-425c-927f-84bbc35f5191
Content-Type: application/json

--- request body ---
{"handle":"qa-474d97e45c26","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4186df60-01a0-425c-927f-84bbc35f5191
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca484c2f-cb08-408e-839e-77ea94ec1bdd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c5d7323c-17dc-4791-a9c3-33f618109c09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5d7323c-17dc-4791-a9c3-33f618109c09
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8e5593448f65","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5d7323c-17dc-4791-a9c3-33f618109c09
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
Location: /v1/conversations/cnv_1e391399-bc27-4627-9ace-5d989409da62
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1e391399-bc27-4627-9ace-5d989409da62","subject":"Error contract","status":"open","region":"eu","participants":["qa-474d97e45c26","qa-8e5593448f65"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.549709652Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1e391399-bc27-4627-9ace-5d989409da62/messages
correlation: qa-e83b04f4-eb09-4644-82eb-da48d1a51a0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e83b04f4-eb09-4644-82eb-da48d1a51a0f
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e83b04f4-eb09-4644-82eb-da48d1a51a0f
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_1e391399-bc27-4627-9ace-5d989409da62/messages","correlationId":"qa-e83b04f4-eb09-4644-82eb-da48d1a51a0f","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-58a94e27-6a48-46f2-96b5-2edcbc76674c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58a94e27-6a48-46f2-96b5-2edcbc76674c
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5593448f65","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-58a94e27-6a48-46f2-96b5-2edcbc76674c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe928047-2962-49d4-a923-64f60c151cc1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1bff0bd-033b-4814-9b15-342e827752de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1bff0bd-033b-4814-9b15-342e827752de
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1bff0bd-033b-4814-9b15-342e827752de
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
correlation: qa-1c078a6e-7233-4d1c-9bcc-8fc8faba5d8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c078a6e-7233-4d1c-9bcc-8fc8faba5d8c
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5593448f65","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c078a6e-7233-4d1c-9bcc-8fc8faba5d8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c078a6e-7233-4d1c-9bcc-8fc8faba5d8c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac3a8e01-4729-48fa-aee9-7ec75d8b9922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac3a8e01-4729-48fa-aee9-7ec75d8b9922
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac3a8e01-4729-48fa-aee9-7ec75d8b9922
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f22ba6c6-0f7c-47ed-b78e-9a83cb317e5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f22ba6c6-0f7c-47ed-b78e-9a83cb317e5d
Content-Type: application/json

--- request body ---
{"handle":"qa-474d97e45c26","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f22ba6c6-0f7c-47ed-b78e-9a83cb317e5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f22ba6c6-0f7c-47ed-b78e-9a83cb317e5d"}
```
