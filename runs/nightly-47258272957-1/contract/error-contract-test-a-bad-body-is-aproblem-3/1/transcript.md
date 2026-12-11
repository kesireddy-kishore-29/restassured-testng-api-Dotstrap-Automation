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
| 1 | `POST /v1/accounts` | 201 | 81 | `qa-1926760d-ba89-4a1a-b3b8-1b2ec7de3eb0` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-82959eac-7e2b-4e9f-aa43-6a244e636f58` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-570c36c5-aa07-41a3-9284-05507ad54ffc` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-9e990df0-76fe-456f-9e19-e3fc0eb10776` |
| 5 | `POST /v1/accounts` | 400 | 16 | `qa-ad319b57-d0ac-4b18-a9f4-76ff99eb418f` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-d903bd2c-b722-4aea-bb5d-312601de560b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-0a3a604c-5a47-400f-bfa4-927b6a118d84` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-7d7b9aa2-d19b-4086-a91c-cdbb785ca1ec` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-abf92917-e8da-4aae-968d-5e4b71226230` |
| 10 | `POST /v1/auth/token` | 401 | 40 | `qa-1c06ce05-3b0a-40f3-a3e3-74816e299502` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1926760d-ba89-4a1a-b3b8-1b2ec7de3eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1926760d-ba89-4a1a-b3b8-1b2ec7de3eb0
Content-Type: application/json

--- request body ---
{"handle":"qa-9684b35ccefc","displayName":"QA 9684b35ccefc","password":"****","region":"eu"}

--- response: 201 in 81 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1926760d-ba89-4a1a-b3b8-1b2ec7de3eb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-9684b35ccefc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5bde7a24-4f72-436a-94d0-1fbff0fef8cf","handle":"qa-9684b35ccefc","displayName":"QA 9684b35ccefc","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.885760572Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-82959eac-7e2b-4e9f-aa43-6a244e636f58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82959eac-7e2b-4e9f-aa43-6a244e636f58
Content-Type: application/json

--- request body ---
{"handle":"qa-ab1971ecbeb4","displayName":"QA ab1971ecbeb4","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-82959eac-7e2b-4e9f-aa43-6a244e636f58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-ab1971ecbeb4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_25da3cfd-66e0-4137-aee6-4698da29b319","handle":"qa-ab1971ecbeb4","displayName":"QA ab1971ecbeb4","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.968078302Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-570c36c5-aa07-41a3-9284-05507ad54ffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570c36c5-aa07-41a3-9284-05507ad54ffc
Content-Type: application/json

--- request body ---
{"handle":"qa-9684b35ccefc","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-570c36c5-aa07-41a3-9284-05507ad54ffc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5bde7a24-4f72-436a-94d0-1fbff0fef8cf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9e990df0-76fe-456f-9e19-e3fc0eb10776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e990df0-76fe-456f-9e19-e3fc0eb10776
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ab1971ecbeb4","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e990df0-76fe-456f-9e19-e3fc0eb10776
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
Location: /v1/conversations/cnv_5b7bcf88-bf20-42c9-9604-d53e75754d53
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5b7bcf88-bf20-42c9-9604-d53e75754d53","subject":"Error contract","status":"open","region":"eu","participants":["qa-9684b35ccefc","qa-ab1971ecbeb4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.125372017Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-ad319b57-d0ac-4b18-a9f4-76ff99eb418f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad319b57-d0ac-4b18-a9f4-76ff99eb418f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad319b57-d0ac-4b18-a9f4-76ff99eb418f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-ad319b57-d0ac-4b18-a9f4-76ff99eb418f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d903bd2c-b722-4aea-bb5d-312601de560b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d903bd2c-b722-4aea-bb5d-312601de560b
Content-Type: application/json

--- request body ---
{"handle":"qa-ab1971ecbeb4","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d903bd2c-b722-4aea-bb5d-312601de560b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_25da3cfd-66e0-4137-aee6-4698da29b319"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a3a604c-5a47-400f-bfa4-927b6a118d84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a3a604c-5a47-400f-bfa4-927b6a118d84
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a3a604c-5a47-400f-bfa4-927b6a118d84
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
correlation: qa-7d7b9aa2-d19b-4086-a91c-cdbb785ca1ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d7b9aa2-d19b-4086-a91c-cdbb785ca1ec
Content-Type: application/json

--- request body ---
{"handle":"qa-ab1971ecbeb4","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d7b9aa2-d19b-4086-a91c-cdbb785ca1ec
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d7b9aa2-d19b-4086-a91c-cdbb785ca1ec"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-abf92917-e8da-4aae-968d-5e4b71226230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf92917-e8da-4aae-968d-5e4b71226230
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-abf92917-e8da-4aae-968d-5e4b71226230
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
correlation: qa-1c06ce05-3b0a-40f3-a3e3-74816e299502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c06ce05-3b0a-40f3-a3e3-74816e299502
Content-Type: application/json

--- request body ---
{"handle":"qa-9684b35ccefc","password":"****"}

--- response: 401 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c06ce05-3b0a-40f3-a3e3-74816e299502
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c06ce05-3b0a-40f3-a3e3-74816e299502"}
```
