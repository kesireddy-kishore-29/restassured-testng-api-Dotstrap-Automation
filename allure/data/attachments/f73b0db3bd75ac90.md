# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 468 | `qa-eeebe2ab-910d-4108-9938-cc75d558a6c5` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-7ca53a23-1778-46f6-9140-eb7f8650f38f` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-25138da0-2a8b-4ac7-a40c-804a192a7897` |
| 4 | `POST /v1/conversations` | 201 | 65 | `qa-767f0eb2-aae9-4bb9-baa6-0f49f0360e62` |
| 5 | `POST /v1/accounts` | 503 | 7 | `qa-51e08933-ed24-46d8-bfad-a62ca8de737f` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-13e05bb3-96d1-485e-9294-1165d9fb8688` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-548b7fc5-4a72-439f-b740-cbc23be9278d` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-3ba73d44-3d1a-4e08-b4a9-71e50d87f7ae` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-ced27024-a8f9-4be6-9f4e-8448bc1db566` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-72afd834-7481-495f-a2c0-13f202989eb1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eeebe2ab-910d-4108-9938-cc75d558a6c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeebe2ab-910d-4108-9938-cc75d558a6c5
Content-Type: application/json

--- request body ---
{"handle":"qa-331ba6d4312e","displayName":"QA 331ba6d4312e","password":"****","region":"eu"}

--- response: 201 in 468 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeebe2ab-910d-4108-9938-cc75d558a6c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-331ba6d4312e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b6235f13-c4c5-48c3-810f-5c2525bc18e5","handle":"qa-331ba6d4312e","displayName":"QA 331ba6d4312e","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.825414339Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ca53a23-1778-46f6-9140-eb7f8650f38f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ca53a23-1778-46f6-9140-eb7f8650f38f
Content-Type: application/json

--- request body ---
{"handle":"qa-d78261608749","displayName":"QA d78261608749","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ca53a23-1778-46f6-9140-eb7f8650f38f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-d78261608749
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d98ed3c-5654-4c7d-a195-7e42564f6016","handle":"qa-d78261608749","displayName":"QA d78261608749","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.152195960Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-25138da0-2a8b-4ac7-a40c-804a192a7897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25138da0-2a8b-4ac7-a40c-804a192a7897
Content-Type: application/json

--- request body ---
{"handle":"qa-331ba6d4312e","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-25138da0-2a8b-4ac7-a40c-804a192a7897
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b6235f13-c4c5-48c3-810f-5c2525bc18e5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-767f0eb2-aae9-4bb9-baa6-0f49f0360e62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-767f0eb2-aae9-4bb9-baa6-0f49f0360e62
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d78261608749","subject":"Error contract","message":"Hi"}

--- response: 201 in 65 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-767f0eb2-aae9-4bb9-baa6-0f49f0360e62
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
Location: /v1/conversations/cnv_ca5efe8c-032c-4b0f-9582-b334161d70f5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ca5efe8c-032c-4b0f-9582-b334161d70f5","subject":"Error contract","status":"open","region":"eu","participants":["qa-331ba6d4312e","qa-d78261608749"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.335804754Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-51e08933-ed24-46d8-bfad-a62ca8de737f

--- request headers ---
Accept: application/json
X-Fault-Key: aca4089b-4fd1-4ca1-ba97-be483e881de2
X-Fault: unavailable-once
X-Correlation-Id: qa-51e08933-ed24-46d8-bfad-a62ca8de737f
Content-Type: application/json

--- request body ---
{"handle":"qa-1daac50c3b0d","displayName":"QA 1daac50c3b0d","password":"****","region":"eu"}

--- response: 503 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51e08933-ed24-46d8-bfad-a62ca8de737f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-51e08933-ed24-46d8-bfad-a62ca8de737f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-13e05bb3-96d1-485e-9294-1165d9fb8688

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e05bb3-96d1-485e-9294-1165d9fb8688
Content-Type: application/json

--- request body ---
{"handle":"qa-d78261608749","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-13e05bb3-96d1-485e-9294-1165d9fb8688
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d98ed3c-5654-4c7d-a195-7e42564f6016"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-548b7fc5-4a72-439f-b740-cbc23be9278d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-548b7fc5-4a72-439f-b740-cbc23be9278d
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-548b7fc5-4a72-439f-b740-cbc23be9278d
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
correlation: qa-3ba73d44-3d1a-4e08-b4a9-71e50d87f7ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ba73d44-3d1a-4e08-b4a9-71e50d87f7ae
Content-Type: application/json

--- request body ---
{"handle":"qa-d78261608749","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ba73d44-3d1a-4e08-b4a9-71e50d87f7ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ba73d44-3d1a-4e08-b4a9-71e50d87f7ae"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ced27024-a8f9-4be6-9f4e-8448bc1db566

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ced27024-a8f9-4be6-9f4e-8448bc1db566
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ced27024-a8f9-4be6-9f4e-8448bc1db566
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
correlation: qa-72afd834-7481-495f-a2c0-13f202989eb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72afd834-7481-495f-a2c0-13f202989eb1
Content-Type: application/json

--- request body ---
{"handle":"qa-331ba6d4312e","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72afd834-7481-495f-a2c0-13f202989eb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72afd834-7481-495f-a2c0-13f202989eb1"}
```
