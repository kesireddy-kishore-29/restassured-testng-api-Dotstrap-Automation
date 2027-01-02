# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-8bd7b537-6882-405a-a6e9-4310ad1a2018` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-32856b37-0a57-494d-8c6a-2f2622b4b3ae` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-889ff90c-2286-4a54-b1c4-4145f1a2f39d` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-779242c0-5d68-402b-91fe-12b72a7a4e1e` |
| 5 | `PATCH /v1/accounts/me` | 415 | 30 | `qa-3d1f82f9-1c8e-4add-bfb9-0678be9461ad` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-ad14209a-478f-4a93-ae6d-c34c152a75ac` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-f554ee0a-0369-46bb-b71d-56a48686167a` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-75ff1291-3922-4c2f-b0af-fb12340c52fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-c00f0b21-25c0-4746-8610-7d025bf61050` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-51731dd2-e44c-4812-ad55-9a55773cab4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bd7b537-6882-405a-a6e9-4310ad1a2018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bd7b537-6882-405a-a6e9-4310ad1a2018
Content-Type: application/json

--- request body ---
{"handle":"qa-833286d753f8","displayName":"QA 833286d753f8","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bd7b537-6882-405a-a6e9-4310ad1a2018
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Location: /v1/accounts/qa-833286d753f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0110841a-81dd-4604-9ba7-1796a249f068","handle":"qa-833286d753f8","displayName":"QA 833286d753f8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.047234560Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-32856b37-0a57-494d-8c6a-2f2622b4b3ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32856b37-0a57-494d-8c6a-2f2622b4b3ae
Content-Type: application/json

--- request body ---
{"handle":"qa-b9188f8a288d","displayName":"QA b9188f8a288d","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-32856b37-0a57-494d-8c6a-2f2622b4b3ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Location: /v1/accounts/qa-b9188f8a288d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce25e464-dfb2-4919-8780-865970531b0f","handle":"qa-b9188f8a288d","displayName":"QA b9188f8a288d","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.106725130Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-889ff90c-2286-4a54-b1c4-4145f1a2f39d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-889ff90c-2286-4a54-b1c4-4145f1a2f39d
Content-Type: application/json

--- request body ---
{"handle":"qa-833286d753f8","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-889ff90c-2286-4a54-b1c4-4145f1a2f39d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0110841a-81dd-4604-9ba7-1796a249f068"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-779242c0-5d68-402b-91fe-12b72a7a4e1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-779242c0-5d68-402b-91fe-12b72a7a4e1e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b9188f8a288d","subject":"Error contract","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-779242c0-5d68-402b-91fe-12b72a7a4e1e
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
Location: /v1/conversations/cnv_be5c0b62-f90e-4c6c-b4af-df19c6d8db39
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be5c0b62-f90e-4c6c-b4af-df19c6d8db39","subject":"Error contract","status":"open","region":"eu","participants":["qa-833286d753f8","qa-b9188f8a288d"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.243374505Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3d1f82f9-1c8e-4add-bfb9-0678be9461ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d1f82f9-1c8e-4add-bfb9-0678be9461ad
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d1f82f9-1c8e-4add-bfb9-0678be9461ad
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-3d1f82f9-1c8e-4add-bfb9-0678be9461ad"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad14209a-478f-4a93-ae6d-c34c152a75ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad14209a-478f-4a93-ae6d-c34c152a75ac
Content-Type: application/json

--- request body ---
{"handle":"qa-b9188f8a288d","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad14209a-478f-4a93-ae6d-c34c152a75ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce25e464-dfb2-4919-8780-865970531b0f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f554ee0a-0369-46bb-b71d-56a48686167a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f554ee0a-0369-46bb-b71d-56a48686167a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f554ee0a-0369-46bb-b71d-56a48686167a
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
correlation: qa-75ff1291-3922-4c2f-b0af-fb12340c52fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75ff1291-3922-4c2f-b0af-fb12340c52fd
Content-Type: application/json

--- request body ---
{"handle":"qa-b9188f8a288d","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75ff1291-3922-4c2f-b0af-fb12340c52fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75ff1291-3922-4c2f-b0af-fb12340c52fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c00f0b21-25c0-4746-8610-7d025bf61050

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c00f0b21-25c0-4746-8610-7d025bf61050
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c00f0b21-25c0-4746-8610-7d025bf61050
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
correlation: qa-51731dd2-e44c-4812-ad55-9a55773cab4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51731dd2-e44c-4812-ad55-9a55773cab4f
Content-Type: application/json

--- request body ---
{"handle":"qa-833286d753f8","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51731dd2-e44c-4812-ad55-9a55773cab4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51731dd2-e44c-4812-ad55-9a55773cab4f"}
```
