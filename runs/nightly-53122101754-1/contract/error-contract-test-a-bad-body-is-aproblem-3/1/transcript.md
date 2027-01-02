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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-cadc9f90-0fa4-4d42-9803-1f18b696a4f4` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-385e18f6-0f45-4bf4-8910-e5de89400cfd` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-254345cb-6eb8-429f-bb17-e30a6791c05c` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-35868a68-97a7-4538-8e76-eda0877676c1` |
| 5 | `POST /v1/accounts` | 400 | 25 | `qa-433dc794-1a5a-40ec-946a-5822a4801568` |
| 6 | `POST /v1/auth/token` | 200 | 83 | `qa-89872f40-82a6-4137-85de-3cc3138f6757` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-5217339a-955e-442c-8e90-ba569163aabd` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-cebc2865-bc78-4abe-9847-a6df718e3952` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-0a54c46f-9d3e-439e-b45d-1b8f80c3d192` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-3f494611-bfcf-4857-a6a1-6ca3d5e55c08` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cadc9f90-0fa4-4d42-9803-1f18b696a4f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cadc9f90-0fa4-4d42-9803-1f18b696a4f4
Content-Type: application/json

--- request body ---
{"handle":"qa-9d2ef168cebf","displayName":"QA 9d2ef168cebf","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-cadc9f90-0fa4-4d42-9803-1f18b696a4f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-9d2ef168cebf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c86516d-f2ec-4dea-a12b-4576396f81fc","handle":"qa-9d2ef168cebf","displayName":"QA 9d2ef168cebf","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.326719529Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-385e18f6-0f45-4bf4-8910-e5de89400cfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-385e18f6-0f45-4bf4-8910-e5de89400cfd
Content-Type: application/json

--- request body ---
{"handle":"qa-6107232f19c0","displayName":"QA 6107232f19c0","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-385e18f6-0f45-4bf4-8910-e5de89400cfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-6107232f19c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b36441ec-094f-4bbf-a8ec-fefa2d711961","handle":"qa-6107232f19c0","displayName":"QA 6107232f19c0","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.393126543Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-254345cb-6eb8-429f-bb17-e30a6791c05c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-254345cb-6eb8-429f-bb17-e30a6791c05c
Content-Type: application/json

--- request body ---
{"handle":"qa-9d2ef168cebf","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-254345cb-6eb8-429f-bb17-e30a6791c05c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c86516d-f2ec-4dea-a12b-4576396f81fc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35868a68-97a7-4538-8e76-eda0877676c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35868a68-97a7-4538-8e76-eda0877676c1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6107232f19c0","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-35868a68-97a7-4538-8e76-eda0877676c1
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
Location: /v1/conversations/cnv_75358881-1739-4254-ab62-85c1ad785946
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_75358881-1739-4254-ab62-85c1ad785946","subject":"Error contract","status":"open","region":"eu","participants":["qa-9d2ef168cebf","qa-6107232f19c0"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.518805117Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-433dc794-1a5a-40ec-946a-5822a4801568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-433dc794-1a5a-40ec-946a-5822a4801568
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-433dc794-1a5a-40ec-946a-5822a4801568
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-433dc794-1a5a-40ec-946a-5822a4801568"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-89872f40-82a6-4137-85de-3cc3138f6757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89872f40-82a6-4137-85de-3cc3138f6757
Content-Type: application/json

--- request body ---
{"handle":"qa-6107232f19c0","password":"****"}

--- response: 200 in 83 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-89872f40-82a6-4137-85de-3cc3138f6757
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b36441ec-094f-4bbf-a8ec-fefa2d711961"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5217339a-955e-442c-8e90-ba569163aabd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5217339a-955e-442c-8e90-ba569163aabd
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5217339a-955e-442c-8e90-ba569163aabd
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
correlation: qa-cebc2865-bc78-4abe-9847-a6df718e3952

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cebc2865-bc78-4abe-9847-a6df718e3952
Content-Type: application/json

--- request body ---
{"handle":"qa-6107232f19c0","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cebc2865-bc78-4abe-9847-a6df718e3952
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cebc2865-bc78-4abe-9847-a6df718e3952"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a54c46f-9d3e-439e-b45d-1b8f80c3d192

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a54c46f-9d3e-439e-b45d-1b8f80c3d192
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a54c46f-9d3e-439e-b45d-1b8f80c3d192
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
correlation: qa-3f494611-bfcf-4857-a6a1-6ca3d5e55c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f494611-bfcf-4857-a6a1-6ca3d5e55c08
Content-Type: application/json

--- request body ---
{"handle":"qa-9d2ef168cebf","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f494611-bfcf-4857-a6a1-6ca3d5e55c08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f494611-bfcf-4857-a6a1-6ca3d5e55c08"}
```
