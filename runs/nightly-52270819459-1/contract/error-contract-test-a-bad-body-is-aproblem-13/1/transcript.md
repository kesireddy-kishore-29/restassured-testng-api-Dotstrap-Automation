# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-530b2b44-0fc6-461f-af90-b6eec3d1396f` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-e9f516bd-ed3d-4be5-a1ec-0c5006b31978` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-cc261722-d1c5-4230-9ccf-521e32378975` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-0d56b1df-a9f2-4df1-a786-2ad02f31fe38` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 7 | `qa-a4ba07f6-593c-4c9c-af79-4c8e19935898` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-52cb1803-3b93-4c6b-9a75-730a27910c84` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-bc847ecb-38e7-4654-8885-e0b9c06d7177` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-5a187ab4-ed36-41ae-b4f0-ac7a1b254fad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ca1e0c66-3692-4d9e-9b52-8560669f6565` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-677f306c-97a0-4e92-90c2-43469e95aea1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-530b2b44-0fc6-461f-af90-b6eec3d1396f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-530b2b44-0fc6-461f-af90-b6eec3d1396f
Content-Type: application/json

--- request body ---
{"handle":"qa-d60b8c5c4408","displayName":"QA d60b8c5c4408","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-530b2b44-0fc6-461f-af90-b6eec3d1396f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Location: /v1/accounts/qa-d60b8c5c4408
X-Served-Region: eu
Content-Length: 181

{"id":"acc_726367ce-49dc-4715-88cc-cad8241c7066","handle":"qa-d60b8c5c4408","displayName":"QA d60b8c5c4408","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.693076392Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e9f516bd-ed3d-4be5-a1ec-0c5006b31978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9f516bd-ed3d-4be5-a1ec-0c5006b31978
Content-Type: application/json

--- request body ---
{"handle":"qa-e2c2ee8c1de5","displayName":"QA e2c2ee8c1de5","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9f516bd-ed3d-4be5-a1ec-0c5006b31978
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Location: /v1/accounts/qa-e2c2ee8c1de5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_deafcbfd-08b0-4b4e-85fb-7815ff77846c","handle":"qa-e2c2ee8c1de5","displayName":"QA e2c2ee8c1de5","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.732352744Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cc261722-d1c5-4230-9ccf-521e32378975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc261722-d1c5-4230-9ccf-521e32378975
Content-Type: application/json

--- request body ---
{"handle":"qa-d60b8c5c4408","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc261722-d1c5-4230-9ccf-521e32378975
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_726367ce-49dc-4715-88cc-cad8241c7066"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0d56b1df-a9f2-4df1-a786-2ad02f31fe38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d56b1df-a9f2-4df1-a786-2ad02f31fe38
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e2c2ee8c1de5","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d56b1df-a9f2-4df1-a786-2ad02f31fe38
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
Location: /v1/conversations/cnv_bdc63a73-983a-4b1f-93a0-860f50471cfa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bdc63a73-983a-4b1f-93a0-860f50471cfa","subject":"Error contract","status":"open","region":"eu","participants":["qa-d60b8c5c4408","qa-e2c2ee8c1de5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.821668855Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bdc63a73-983a-4b1f-93a0-860f50471cfa/messages
correlation: qa-a4ba07f6-593c-4c9c-af79-4c8e19935898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ba07f6-593c-4c9c-af79-4c8e19935898
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ba07f6-593c-4c9c-af79-4c8e19935898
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_bdc63a73-983a-4b1f-93a0-860f50471cfa/messages","correlationId":"qa-a4ba07f6-593c-4c9c-af79-4c8e19935898"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-52cb1803-3b93-4c6b-9a75-730a27910c84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52cb1803-3b93-4c6b-9a75-730a27910c84
Content-Type: application/json

--- request body ---
{"handle":"qa-e2c2ee8c1de5","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-52cb1803-3b93-4c6b-9a75-730a27910c84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_deafcbfd-08b0-4b4e-85fb-7815ff77846c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc847ecb-38e7-4654-8885-e0b9c06d7177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc847ecb-38e7-4654-8885-e0b9c06d7177
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc847ecb-38e7-4654-8885-e0b9c06d7177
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
correlation: qa-5a187ab4-ed36-41ae-b4f0-ac7a1b254fad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a187ab4-ed36-41ae-b4f0-ac7a1b254fad
Content-Type: application/json

--- request body ---
{"handle":"qa-e2c2ee8c1de5","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a187ab4-ed36-41ae-b4f0-ac7a1b254fad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a187ab4-ed36-41ae-b4f0-ac7a1b254fad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca1e0c66-3692-4d9e-9b52-8560669f6565

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca1e0c66-3692-4d9e-9b52-8560669f6565
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca1e0c66-3692-4d9e-9b52-8560669f6565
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
correlation: qa-677f306c-97a0-4e92-90c2-43469e95aea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-677f306c-97a0-4e92-90c2-43469e95aea1
Content-Type: application/json

--- request body ---
{"handle":"qa-d60b8c5c4408","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-677f306c-97a0-4e92-90c2-43469e95aea1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-677f306c-97a0-4e92-90c2-43469e95aea1"}
```
