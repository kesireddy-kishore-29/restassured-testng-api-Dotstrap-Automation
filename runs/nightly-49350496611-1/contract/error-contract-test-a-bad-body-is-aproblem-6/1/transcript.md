# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-8dd862c4-7a7e-4980-8ac4-1a43e78a041a` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-e7e5c7a6-9263-414a-85d4-b41614332e75` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-76eeed13-b582-44b4-95f4-205e45ddf768` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-62ac2f69-c3a3-4ba7-9d75-62245a459509` |
| 5 | `PATCH /v1/accounts/me` | 400 | 16 | `qa-3690e659-be5e-4ffc-b60c-7ae9bceeb092` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-29f1e23b-2931-470c-8e7d-c5c2486fd9e8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f87836e6-ed8e-454a-b172-9de3b98aa7f2` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-b71115e6-dfc2-4ad3-abc0-05d6c10c477b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-84f5828e-0a52-4b91-929e-dfdeed9fd27d` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-6e767936-8885-4895-8077-69f6916de92d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8dd862c4-7a7e-4980-8ac4-1a43e78a041a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dd862c4-7a7e-4980-8ac4-1a43e78a041a
Content-Type: application/json

--- request body ---
{"handle":"qa-d76843f17e7b","displayName":"QA d76843f17e7b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dd862c4-7a7e-4980-8ac4-1a43e78a041a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 9
Location: /v1/accounts/qa-d76843f17e7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e67edd86-5395-446f-89c9-85f6aebc0d54","handle":"qa-d76843f17e7b","displayName":"QA d76843f17e7b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.994630767Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e7e5c7a6-9263-414a-85d4-b41614332e75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e5c7a6-9263-414a-85d4-b41614332e75
Content-Type: application/json

--- request body ---
{"handle":"qa-afc86409d46b","displayName":"QA afc86409d46b","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7e5c7a6-9263-414a-85d4-b41614332e75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 9
Location: /v1/accounts/qa-afc86409d46b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe209de5-e26f-449a-9ac2-1a4c63336eb8","handle":"qa-afc86409d46b","displayName":"QA afc86409d46b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.080155743Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-76eeed13-b582-44b4-95f4-205e45ddf768

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76eeed13-b582-44b4-95f4-205e45ddf768
Content-Type: application/json

--- request body ---
{"handle":"qa-d76843f17e7b","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-76eeed13-b582-44b4-95f4-205e45ddf768
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e67edd86-5395-446f-89c9-85f6aebc0d54"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-62ac2f69-c3a3-4ba7-9d75-62245a459509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62ac2f69-c3a3-4ba7-9d75-62245a459509
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-afc86409d46b","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-62ac2f69-c3a3-4ba7-9d75-62245a459509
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
Location: /v1/conversations/cnv_90dad2df-b044-442a-838a-824ad9aa7e01
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_90dad2df-b044-442a-838a-824ad9aa7e01","subject":"Error contract","status":"open","region":"eu","participants":["qa-d76843f17e7b","qa-afc86409d46b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.180206141Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3690e659-be5e-4ffc-b60c-7ae9bceeb092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3690e659-be5e-4ffc-b60c-7ae9bceeb092
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3690e659-be5e-4ffc-b60c-7ae9bceeb092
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-3690e659-be5e-4ffc-b60c-7ae9bceeb092"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-29f1e23b-2931-470c-8e7d-c5c2486fd9e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29f1e23b-2931-470c-8e7d-c5c2486fd9e8
Content-Type: application/json

--- request body ---
{"handle":"qa-afc86409d46b","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-29f1e23b-2931-470c-8e7d-c5c2486fd9e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe209de5-e26f-449a-9ac2-1a4c63336eb8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f87836e6-ed8e-454a-b172-9de3b98aa7f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f87836e6-ed8e-454a-b172-9de3b98aa7f2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f87836e6-ed8e-454a-b172-9de3b98aa7f2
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
correlation: qa-b71115e6-dfc2-4ad3-abc0-05d6c10c477b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b71115e6-dfc2-4ad3-abc0-05d6c10c477b
Content-Type: application/json

--- request body ---
{"handle":"qa-afc86409d46b","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b71115e6-dfc2-4ad3-abc0-05d6c10c477b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b71115e6-dfc2-4ad3-abc0-05d6c10c477b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84f5828e-0a52-4b91-929e-dfdeed9fd27d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f5828e-0a52-4b91-929e-dfdeed9fd27d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84f5828e-0a52-4b91-929e-dfdeed9fd27d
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
correlation: qa-6e767936-8885-4895-8077-69f6916de92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e767936-8885-4895-8077-69f6916de92d
Content-Type: application/json

--- request body ---
{"handle":"qa-d76843f17e7b","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e767936-8885-4895-8077-69f6916de92d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e767936-8885-4895-8077-69f6916de92d"}
```
