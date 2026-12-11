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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-95307f7f-2e5a-4651-b853-94a05215235f` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-0e2fde91-4107-4776-b0d0-901f434dc4b1` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-bb925e35-4d46-438e-ac8d-61102fe484eb` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-bd5c0370-2ee3-4a90-b152-9661fdd6a720` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 12 | `qa-50a3d82b-0e43-48fe-a96f-7b774a3d0dcd` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-2e5c9530-ebb1-4d5a-9b24-0956786eb4e6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-f06cde38-151f-4072-8dfe-c7f06c53f0ae` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-db2f0639-f915-43d5-8e25-de0422dd27a9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-c7ef89a2-9410-4186-83f3-7b00fab3a2ae` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-c2fad05a-511c-473e-b296-bf6d504bc851` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-95307f7f-2e5a-4651-b853-94a05215235f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95307f7f-2e5a-4651-b853-94a05215235f
Content-Type: application/json

--- request body ---
{"handle":"qa-5541a52bd35d","displayName":"QA 5541a52bd35d","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-95307f7f-2e5a-4651-b853-94a05215235f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Location: /v1/accounts/qa-5541a52bd35d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2318e794-f9f5-4c97-9e6a-aee397487aab","handle":"qa-5541a52bd35d","displayName":"QA 5541a52bd35d","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.092616353Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0e2fde91-4107-4776-b0d0-901f434dc4b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e2fde91-4107-4776-b0d0-901f434dc4b1
Content-Type: application/json

--- request body ---
{"handle":"qa-500d76107dc2","displayName":"QA 500d76107dc2","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e2fde91-4107-4776-b0d0-901f434dc4b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Location: /v1/accounts/qa-500d76107dc2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35327395-c480-4040-9e71-fb294891ea81","handle":"qa-500d76107dc2","displayName":"QA 500d76107dc2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.145115328Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb925e35-4d46-438e-ac8d-61102fe484eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb925e35-4d46-438e-ac8d-61102fe484eb
Content-Type: application/json

--- request body ---
{"handle":"qa-5541a52bd35d","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb925e35-4d46-438e-ac8d-61102fe484eb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2318e794-f9f5-4c97-9e6a-aee397487aab"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bd5c0370-2ee3-4a90-b152-9661fdd6a720

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd5c0370-2ee3-4a90-b152-9661fdd6a720
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-500d76107dc2","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd5c0370-2ee3-4a90-b152-9661fdd6a720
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
Location: /v1/conversations/cnv_df09c5b9-703e-47b0-adda-ae7f1eadc14c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df09c5b9-703e-47b0-adda-ae7f1eadc14c","subject":"Error contract","status":"open","region":"eu","participants":["qa-5541a52bd35d","qa-500d76107dc2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.209341513Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_df09c5b9-703e-47b0-adda-ae7f1eadc14c/messages
correlation: qa-50a3d82b-0e43-48fe-a96f-7b774a3d0dcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50a3d82b-0e43-48fe-a96f-7b774a3d0dcd
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50a3d82b-0e43-48fe-a96f-7b774a3d0dcd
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_df09c5b9-703e-47b0-adda-ae7f1eadc14c/messages","correlationId":"qa-50a3d82b-0e43-48fe-a96f-7b774a3d0dcd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2e5c9530-ebb1-4d5a-9b24-0956786eb4e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e5c9530-ebb1-4d5a-9b24-0956786eb4e6
Content-Type: application/json

--- request body ---
{"handle":"qa-500d76107dc2","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e5c9530-ebb1-4d5a-9b24-0956786eb4e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35327395-c480-4040-9e71-fb294891ea81"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f06cde38-151f-4072-8dfe-c7f06c53f0ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f06cde38-151f-4072-8dfe-c7f06c53f0ae
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f06cde38-151f-4072-8dfe-c7f06c53f0ae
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
correlation: qa-db2f0639-f915-43d5-8e25-de0422dd27a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2f0639-f915-43d5-8e25-de0422dd27a9
Content-Type: application/json

--- request body ---
{"handle":"qa-500d76107dc2","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db2f0639-f915-43d5-8e25-de0422dd27a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db2f0639-f915-43d5-8e25-de0422dd27a9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7ef89a2-9410-4186-83f3-7b00fab3a2ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ef89a2-9410-4186-83f3-7b00fab3a2ae
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7ef89a2-9410-4186-83f3-7b00fab3a2ae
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
correlation: qa-c2fad05a-511c-473e-b296-bf6d504bc851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2fad05a-511c-473e-b296-bf6d504bc851
Content-Type: application/json

--- request body ---
{"handle":"qa-5541a52bd35d","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2fad05a-511c-473e-b296-bf6d504bc851
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2fad05a-511c-473e-b296-bf6d504bc851"}
```
