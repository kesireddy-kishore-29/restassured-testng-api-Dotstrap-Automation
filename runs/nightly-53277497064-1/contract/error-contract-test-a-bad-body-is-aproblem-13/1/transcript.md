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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-d26edbde-e809-49b2-93f0-5b7afd2c1242` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-72e3dcbd-b8f4-42ed-bced-7713c349ae98` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-0a898f66-0d84-453e-a644-19df6c2355e1` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-5324e53f-2068-4c61-bc72-65a35ed4911a` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 15 | `qa-ca9a2d7b-91c7-4f21-8d37-f84248bfd9aa` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-193c1fc0-14b8-4419-8ba3-03ddd8dec690` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-27b40e8a-1ca1-49fc-ac18-3c19ef6b86d2` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-4b10168a-ec7c-4be0-92ef-b822f07dace8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-364c4c5a-a0d2-4f28-a2b5-480fbf8d9f40` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-460829f0-253a-41ea-86dc-8f3827823426` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d26edbde-e809-49b2-93f0-5b7afd2c1242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d26edbde-e809-49b2-93f0-5b7afd2c1242
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ca2527e14b","displayName":"QA f9ca2527e14b","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d26edbde-e809-49b2-93f0-5b7afd2c1242
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Location: /v1/accounts/qa-f9ca2527e14b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca8f22e5-b7e5-4ddc-8086-9e0398b84b45","handle":"qa-f9ca2527e14b","displayName":"QA f9ca2527e14b","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.443781109Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-72e3dcbd-b8f4-42ed-bced-7713c349ae98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e3dcbd-b8f4-42ed-bced-7713c349ae98
Content-Type: application/json

--- request body ---
{"handle":"qa-118e375e9cdb","displayName":"QA 118e375e9cdb","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-72e3dcbd-b8f4-42ed-bced-7713c349ae98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Location: /v1/accounts/qa-118e375e9cdb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cea9bd75-32fe-4af0-ad99-95d58e7883a3","handle":"qa-118e375e9cdb","displayName":"QA 118e375e9cdb","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.472979772Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0a898f66-0d84-453e-a644-19df6c2355e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a898f66-0d84-453e-a644-19df6c2355e1
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ca2527e14b","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a898f66-0d84-453e-a644-19df6c2355e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca8f22e5-b7e5-4ddc-8086-9e0398b84b45"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5324e53f-2068-4c61-bc72-65a35ed4911a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5324e53f-2068-4c61-bc72-65a35ed4911a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-118e375e9cdb","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5324e53f-2068-4c61-bc72-65a35ed4911a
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
Location: /v1/conversations/cnv_8f912843-c42c-4301-8e51-db4a8c10799f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8f912843-c42c-4301-8e51-db4a8c10799f","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9ca2527e14b","qa-118e375e9cdb"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.522166912Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8f912843-c42c-4301-8e51-db4a8c10799f/messages
correlation: qa-ca9a2d7b-91c7-4f21-8d37-f84248bfd9aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca9a2d7b-91c7-4f21-8d37-f84248bfd9aa
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca9a2d7b-91c7-4f21-8d37-f84248bfd9aa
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_8f912843-c42c-4301-8e51-db4a8c10799f/messages","correlationId":"qa-ca9a2d7b-91c7-4f21-8d37-f84248bfd9aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-193c1fc0-14b8-4419-8ba3-03ddd8dec690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193c1fc0-14b8-4419-8ba3-03ddd8dec690
Content-Type: application/json

--- request body ---
{"handle":"qa-118e375e9cdb","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-193c1fc0-14b8-4419-8ba3-03ddd8dec690
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cea9bd75-32fe-4af0-ad99-95d58e7883a3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27b40e8a-1ca1-49fc-ac18-3c19ef6b86d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27b40e8a-1ca1-49fc-ac18-3c19ef6b86d2
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27b40e8a-1ca1-49fc-ac18-3c19ef6b86d2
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
correlation: qa-4b10168a-ec7c-4be0-92ef-b822f07dace8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b10168a-ec7c-4be0-92ef-b822f07dace8
Content-Type: application/json

--- request body ---
{"handle":"qa-118e375e9cdb","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b10168a-ec7c-4be0-92ef-b822f07dace8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b10168a-ec7c-4be0-92ef-b822f07dace8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-364c4c5a-a0d2-4f28-a2b5-480fbf8d9f40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-364c4c5a-a0d2-4f28-a2b5-480fbf8d9f40
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-364c4c5a-a0d2-4f28-a2b5-480fbf8d9f40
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
correlation: qa-460829f0-253a-41ea-86dc-8f3827823426

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-460829f0-253a-41ea-86dc-8f3827823426
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ca2527e14b","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-460829f0-253a-41ea-86dc-8f3827823426
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-460829f0-253a-41ea-86dc-8f3827823426"}
```
