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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-8d833392-352e-4944-90dd-757a03d07457` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-f6b03dc0-d9bf-467e-be3e-85013bd1f503` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-2f9ed7a9-881b-42f7-b699-de109abdf9e6` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-2490dbfd-2332-4a09-8dc7-19fb2baeff41` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 11 | `qa-07797ff0-b09c-4a1d-a1df-673510efdebd` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-ec388e86-94f0-462d-8f87-d7e2ca17f08a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-2095435f-64fc-41ed-8c7e-fc35266c246e` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-8f2fa90c-d039-44f7-9531-3ff2761d1049` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-6a3626d5-1688-4e03-8f82-19bc406dc058` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-4d7f80ce-e5c1-418b-98ef-b44f0b3da529` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8d833392-352e-4944-90dd-757a03d07457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d833392-352e-4944-90dd-757a03d07457
Content-Type: application/json

--- request body ---
{"handle":"qa-f00f80351f19","displayName":"QA f00f80351f19","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d833392-352e-4944-90dd-757a03d07457
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Location: /v1/accounts/qa-f00f80351f19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3dfa3baf-fff2-4118-8a4c-851d3290a295","handle":"qa-f00f80351f19","displayName":"QA f00f80351f19","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.466527198Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6b03dc0-d9bf-467e-be3e-85013bd1f503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6b03dc0-d9bf-467e-be3e-85013bd1f503
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4ae4a70a05","displayName":"QA 1e4ae4a70a05","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6b03dc0-d9bf-467e-be3e-85013bd1f503
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Location: /v1/accounts/qa-1e4ae4a70a05
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07cffb86-3c51-4964-9967-19bdca15c84a","handle":"qa-1e4ae4a70a05","displayName":"QA 1e4ae4a70a05","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.498419155Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2f9ed7a9-881b-42f7-b699-de109abdf9e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f9ed7a9-881b-42f7-b699-de109abdf9e6
Content-Type: application/json

--- request body ---
{"handle":"qa-f00f80351f19","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f9ed7a9-881b-42f7-b699-de109abdf9e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3dfa3baf-fff2-4118-8a4c-851d3290a295"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2490dbfd-2332-4a09-8dc7-19fb2baeff41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2490dbfd-2332-4a09-8dc7-19fb2baeff41
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e4ae4a70a05","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2490dbfd-2332-4a09-8dc7-19fb2baeff41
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
Location: /v1/conversations/cnv_3bc81ab8-d8a8-47ee-9ff1-8af77fdd4500
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3bc81ab8-d8a8-47ee-9ff1-8af77fdd4500","subject":"Error contract","status":"open","region":"eu","participants":["qa-f00f80351f19","qa-1e4ae4a70a05"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.558203364Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3bc81ab8-d8a8-47ee-9ff1-8af77fdd4500/messages
correlation: qa-07797ff0-b09c-4a1d-a1df-673510efdebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07797ff0-b09c-4a1d-a1df-673510efdebd
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07797ff0-b09c-4a1d-a1df-673510efdebd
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_3bc81ab8-d8a8-47ee-9ff1-8af77fdd4500/messages","correlationId":"qa-07797ff0-b09c-4a1d-a1df-673510efdebd","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ec388e86-94f0-462d-8f87-d7e2ca17f08a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec388e86-94f0-462d-8f87-d7e2ca17f08a
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4ae4a70a05","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec388e86-94f0-462d-8f87-d7e2ca17f08a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07cffb86-3c51-4964-9967-19bdca15c84a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2095435f-64fc-41ed-8c7e-fc35266c246e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2095435f-64fc-41ed-8c7e-fc35266c246e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2095435f-64fc-41ed-8c7e-fc35266c246e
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
correlation: qa-8f2fa90c-d039-44f7-9531-3ff2761d1049

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f2fa90c-d039-44f7-9531-3ff2761d1049
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4ae4a70a05","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f2fa90c-d039-44f7-9531-3ff2761d1049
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f2fa90c-d039-44f7-9531-3ff2761d1049"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a3626d5-1688-4e03-8f82-19bc406dc058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a3626d5-1688-4e03-8f82-19bc406dc058
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a3626d5-1688-4e03-8f82-19bc406dc058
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
correlation: qa-4d7f80ce-e5c1-418b-98ef-b44f0b3da529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d7f80ce-e5c1-418b-98ef-b44f0b3da529
Content-Type: application/json

--- request body ---
{"handle":"qa-f00f80351f19","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d7f80ce-e5c1-418b-98ef-b44f0b3da529
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d7f80ce-e5c1-418b-98ef-b44f0b3da529"}
```
