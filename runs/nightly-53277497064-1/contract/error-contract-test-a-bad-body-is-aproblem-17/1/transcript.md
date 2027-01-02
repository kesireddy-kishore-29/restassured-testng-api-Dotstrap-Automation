# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-1afed64e-d94e-49f0-9995-65b024d0e90b` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-b5a4b6b2-252a-47b5-93d2-bf4d12b7238d` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-6ca793bb-6b37-4e99-a0de-e70ce7fcdd9c` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-2381393e-e448-4478-a0c4-e0aa949c7728` |
| 5 | `POST /v1/credits/purchases` | 422 | 4 | `qa-e8ab4e13-468e-4fbf-b413-add490de4546` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-81e29441-de0b-4b4c-8b45-268cd2e6837c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0c039cc2-7f90-424c-b68a-ec9c19e7fee1` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-54f2b027-cef2-4eda-b281-f4931c2169b2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-35424e72-b874-4c0e-adf8-8ee41b3b12aa` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-2c3ff943-0bb5-44f7-ba84-2f4bc3b0c575` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1afed64e-d94e-49f0-9995-65b024d0e90b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1afed64e-d94e-49f0-9995-65b024d0e90b
Content-Type: application/json

--- request body ---
{"handle":"qa-99b20af7867f","displayName":"QA 99b20af7867f","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1afed64e-d94e-49f0-9995-65b024d0e90b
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
Location: /v1/accounts/qa-99b20af7867f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14c0fab7-2609-4a5b-b254-f3a8c0060624","handle":"qa-99b20af7867f","displayName":"QA 99b20af7867f","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.767993249Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b5a4b6b2-252a-47b5-93d2-bf4d12b7238d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5a4b6b2-252a-47b5-93d2-bf4d12b7238d
Content-Type: application/json

--- request body ---
{"handle":"qa-22bc605d3967","displayName":"QA 22bc605d3967","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5a4b6b2-252a-47b5-93d2-bf4d12b7238d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Location: /v1/accounts/qa-22bc605d3967
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9a2a27f-6b62-4da9-832e-cfcb692ca0d3","handle":"qa-22bc605d3967","displayName":"QA 22bc605d3967","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.788421490Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ca793bb-6b37-4e99-a0de-e70ce7fcdd9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ca793bb-6b37-4e99-a0de-e70ce7fcdd9c
Content-Type: application/json

--- request body ---
{"handle":"qa-99b20af7867f","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ca793bb-6b37-4e99-a0de-e70ce7fcdd9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14c0fab7-2609-4a5b-b254-f3a8c0060624"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2381393e-e448-4478-a0c4-e0aa949c7728

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2381393e-e448-4478-a0c4-e0aa949c7728
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-22bc605d3967","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2381393e-e448-4478-a0c4-e0aa949c7728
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
Location: /v1/conversations/cnv_c7a45868-300a-4d05-b593-5a6241f01b7f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c7a45868-300a-4d05-b593-5a6241f01b7f","subject":"Error contract","status":"open","region":"eu","participants":["qa-99b20af7867f","qa-22bc605d3967"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.840273967Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e8ab4e13-468e-4fbf-b413-add490de4546

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d99feba944e643c1acf672e7b15f3405
X-Correlation-Id: qa-e8ab4e13-468e-4fbf-b413-add490de4546
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8ab4e13-468e-4fbf-b413-add490de4546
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-e8ab4e13-468e-4fbf-b413-add490de4546","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-81e29441-de0b-4b4c-8b45-268cd2e6837c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81e29441-de0b-4b4c-8b45-268cd2e6837c
Content-Type: application/json

--- request body ---
{"handle":"qa-22bc605d3967","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-81e29441-de0b-4b4c-8b45-268cd2e6837c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9a2a27f-6b62-4da9-832e-cfcb692ca0d3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c039cc2-7f90-424c-b68a-ec9c19e7fee1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c039cc2-7f90-424c-b68a-ec9c19e7fee1
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c039cc2-7f90-424c-b68a-ec9c19e7fee1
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
correlation: qa-54f2b027-cef2-4eda-b281-f4931c2169b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54f2b027-cef2-4eda-b281-f4931c2169b2
Content-Type: application/json

--- request body ---
{"handle":"qa-22bc605d3967","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54f2b027-cef2-4eda-b281-f4931c2169b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54f2b027-cef2-4eda-b281-f4931c2169b2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35424e72-b874-4c0e-adf8-8ee41b3b12aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35424e72-b874-4c0e-adf8-8ee41b3b12aa
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35424e72-b874-4c0e-adf8-8ee41b3b12aa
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
correlation: qa-2c3ff943-0bb5-44f7-ba84-2f4bc3b0c575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c3ff943-0bb5-44f7-ba84-2f4bc3b0c575
Content-Type: application/json

--- request body ---
{"handle":"qa-99b20af7867f","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c3ff943-0bb5-44f7-ba84-2f4bc3b0c575
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c3ff943-0bb5-44f7-ba84-2f4bc3b0c575"}
```
