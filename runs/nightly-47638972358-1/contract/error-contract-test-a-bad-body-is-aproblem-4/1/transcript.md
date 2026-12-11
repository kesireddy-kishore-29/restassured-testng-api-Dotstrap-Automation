# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-e1d876c2-0724-4543-9d6d-7f19673636ed` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-ac075f5f-1730-4b25-a423-0fe1e230122e` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-3de7afda-dd1d-4155-a303-199671bc11f1` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-0cc36301-3c9e-4a71-a8b8-1de84ba3034c` |
| 5 | `POST /v1/accounts` | 415 | 6 | `qa-4078325e-c251-4a85-a855-7f2b78065166` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-588806ca-4c47-42d9-a82a-14924e63cb38` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-6312e561-d43d-447f-91b9-edd9fa2069c3` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-069055f5-9552-439b-bc3c-6ab9d8b6d48b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-1d320ae3-47cd-4138-8aea-ab50850aee4a` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-0afc859f-c5c8-490f-b8e0-22710e66e24a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e1d876c2-0724-4543-9d6d-7f19673636ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d876c2-0724-4543-9d6d-7f19673636ed
Content-Type: application/json

--- request body ---
{"handle":"qa-b9d5d911da2e","displayName":"QA b9d5d911da2e","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1d876c2-0724-4543-9d6d-7f19673636ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Location: /v1/accounts/qa-b9d5d911da2e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22cf525e-a8d2-4215-a70d-7b2ff880b810","handle":"qa-b9d5d911da2e","displayName":"QA b9d5d911da2e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.318800246Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ac075f5f-1730-4b25-a423-0fe1e230122e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac075f5f-1730-4b25-a423-0fe1e230122e
Content-Type: application/json

--- request body ---
{"handle":"qa-2b9b72e149d2","displayName":"QA 2b9b72e149d2","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac075f5f-1730-4b25-a423-0fe1e230122e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Location: /v1/accounts/qa-2b9b72e149d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74e5a3ac-190e-42dd-bdf1-7dd5ee90e93f","handle":"qa-2b9b72e149d2","displayName":"QA 2b9b72e149d2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.364388252Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3de7afda-dd1d-4155-a303-199671bc11f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de7afda-dd1d-4155-a303-199671bc11f1
Content-Type: application/json

--- request body ---
{"handle":"qa-b9d5d911da2e","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3de7afda-dd1d-4155-a303-199671bc11f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22cf525e-a8d2-4215-a70d-7b2ff880b810"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0cc36301-3c9e-4a71-a8b8-1de84ba3034c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cc36301-3c9e-4a71-a8b8-1de84ba3034c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2b9b72e149d2","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cc36301-3c9e-4a71-a8b8-1de84ba3034c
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
Location: /v1/conversations/cnv_6c66a5cd-f768-4352-a546-df9d95503502
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6c66a5cd-f768-4352-a546-df9d95503502","subject":"Error contract","status":"open","region":"eu","participants":["qa-b9d5d911da2e","qa-2b9b72e149d2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.404634294Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-4078325e-c251-4a85-a855-7f2b78065166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4078325e-c251-4a85-a855-7f2b78065166
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4078325e-c251-4a85-a855-7f2b78065166
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-4078325e-c251-4a85-a855-7f2b78065166"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-588806ca-4c47-42d9-a82a-14924e63cb38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-588806ca-4c47-42d9-a82a-14924e63cb38
Content-Type: application/json

--- request body ---
{"handle":"qa-2b9b72e149d2","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-588806ca-4c47-42d9-a82a-14924e63cb38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74e5a3ac-190e-42dd-bdf1-7dd5ee90e93f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6312e561-d43d-447f-91b9-edd9fa2069c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6312e561-d43d-447f-91b9-edd9fa2069c3
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6312e561-d43d-447f-91b9-edd9fa2069c3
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
correlation: qa-069055f5-9552-439b-bc3c-6ab9d8b6d48b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-069055f5-9552-439b-bc3c-6ab9d8b6d48b
Content-Type: application/json

--- request body ---
{"handle":"qa-2b9b72e149d2","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-069055f5-9552-439b-bc3c-6ab9d8b6d48b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-069055f5-9552-439b-bc3c-6ab9d8b6d48b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d320ae3-47cd-4138-8aea-ab50850aee4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d320ae3-47cd-4138-8aea-ab50850aee4a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d320ae3-47cd-4138-8aea-ab50850aee4a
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0afc859f-c5c8-490f-b8e0-22710e66e24a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0afc859f-c5c8-490f-b8e0-22710e66e24a
Content-Type: application/json

--- request body ---
{"handle":"qa-b9d5d911da2e","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0afc859f-c5c8-490f-b8e0-22710e66e24a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0afc859f-c5c8-490f-b8e0-22710e66e24a"}
```
