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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-c189463d-c0cd-4cee-a8c4-268a60682d56` |
| 2 | `POST /v1/accounts` | 201 | 86 | `qa-680727f3-0c77-4d56-a211-f1c2c98e219a` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-29269d32-0478-489d-9944-295e47ea627b` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-165b640a-3cd7-499b-8a41-0ba913db4165` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 14 | `qa-2a0541b3-9fe9-4e9f-b7cb-69b01dc325f1` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-a34b5070-9769-4cdd-8279-1498809350d5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-59c57dbb-1c6f-4724-b72c-5e97e5c18098` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-db0ed03b-4498-42fd-b633-5520892c37ca` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-e3996e40-f283-47b5-911e-dd6433470bc7` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-a19647ee-a235-4788-ac18-e2228ae480e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c189463d-c0cd-4cee-a8c4-268a60682d56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c189463d-c0cd-4cee-a8c4-268a60682d56
Content-Type: application/json

--- request body ---
{"handle":"qa-91760c7b2c42","displayName":"QA 91760c7b2c42","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c189463d-c0cd-4cee-a8c4-268a60682d56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Location: /v1/accounts/qa-91760c7b2c42
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b4f0a1a-1620-47d5-ada7-1aa60bfcecdd","handle":"qa-91760c7b2c42","displayName":"QA 91760c7b2c42","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.382597811Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-680727f3-0c77-4d56-a211-f1c2c98e219a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-680727f3-0c77-4d56-a211-f1c2c98e219a
Content-Type: application/json

--- request body ---
{"handle":"qa-1b070fc1f727","displayName":"QA 1b070fc1f727","password":"****","region":"eu"}

--- response: 201 in 86 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-680727f3-0c77-4d56-a211-f1c2c98e219a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Location: /v1/accounts/qa-1b070fc1f727
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af3644d5-db4c-4076-9b18-98604597c20d","handle":"qa-1b070fc1f727","displayName":"QA 1b070fc1f727","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.480920631Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-29269d32-0478-489d-9944-295e47ea627b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29269d32-0478-489d-9944-295e47ea627b
Content-Type: application/json

--- request body ---
{"handle":"qa-91760c7b2c42","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-29269d32-0478-489d-9944-295e47ea627b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b4f0a1a-1620-47d5-ada7-1aa60bfcecdd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-165b640a-3cd7-499b-8a41-0ba913db4165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165b640a-3cd7-499b-8a41-0ba913db4165
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1b070fc1f727","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-165b640a-3cd7-499b-8a41-0ba913db4165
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
Location: /v1/conversations/cnv_e5a7b1d8-3653-449d-87d1-ce4d439dadcd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e5a7b1d8-3653-449d-87d1-ce4d439dadcd","subject":"Error contract","status":"open","region":"eu","participants":["qa-91760c7b2c42","qa-1b070fc1f727"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.596417731Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e5a7b1d8-3653-449d-87d1-ce4d439dadcd/messages
correlation: qa-2a0541b3-9fe9-4e9f-b7cb-69b01dc325f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a0541b3-9fe9-4e9f-b7cb-69b01dc325f1
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a0541b3-9fe9-4e9f-b7cb-69b01dc325f1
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_e5a7b1d8-3653-449d-87d1-ce4d439dadcd/messages","correlationId":"qa-2a0541b3-9fe9-4e9f-b7cb-69b01dc325f1","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a34b5070-9769-4cdd-8279-1498809350d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a34b5070-9769-4cdd-8279-1498809350d5
Content-Type: application/json

--- request body ---
{"handle":"qa-1b070fc1f727","password":"****"}

--- response: 200 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a34b5070-9769-4cdd-8279-1498809350d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af3644d5-db4c-4076-9b18-98604597c20d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59c57dbb-1c6f-4724-b72c-5e97e5c18098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59c57dbb-1c6f-4724-b72c-5e97e5c18098
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59c57dbb-1c6f-4724-b72c-5e97e5c18098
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
correlation: qa-db0ed03b-4498-42fd-b633-5520892c37ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0ed03b-4498-42fd-b633-5520892c37ca
Content-Type: application/json

--- request body ---
{"handle":"qa-1b070fc1f727","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db0ed03b-4498-42fd-b633-5520892c37ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db0ed03b-4498-42fd-b633-5520892c37ca"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3996e40-f283-47b5-911e-dd6433470bc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3996e40-f283-47b5-911e-dd6433470bc7
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3996e40-f283-47b5-911e-dd6433470bc7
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
correlation: qa-a19647ee-a235-4788-ac18-e2228ae480e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19647ee-a235-4788-ac18-e2228ae480e3
Content-Type: application/json

--- request body ---
{"handle":"qa-91760c7b2c42","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a19647ee-a235-4788-ac18-e2228ae480e3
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a19647ee-a235-4788-ac18-e2228ae480e3"}
```
