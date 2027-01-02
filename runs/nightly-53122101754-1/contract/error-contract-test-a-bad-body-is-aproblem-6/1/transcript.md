# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 75 | `qa-997abb16-edea-4940-9a87-6bf91fbe61d0` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-58fa796f-4844-4f2b-b296-5024c2a7427d` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-99d9b2f8-5c86-4f3e-ae2f-b779dd42b82a` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-023b6c60-929b-4f5b-973c-a10d5f46a6b6` |
| 5 | `PATCH /v1/accounts/me` | 400 | 27 | `qa-596a5c3f-34b5-4288-a348-f966b1e4552b` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-c269501f-c05d-4926-b461-69d39fa49fd9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-2f37b3fc-250e-4702-a627-34b069c68320` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-70b5ea1b-7a39-48c0-ab6d-b7597d55592d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cb220945-5da0-4bbd-9e7e-c090f6177ac7` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-aec363f4-def0-4212-9662-b92e26d7fa22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-997abb16-edea-4940-9a87-6bf91fbe61d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-997abb16-edea-4940-9a87-6bf91fbe61d0
Content-Type: application/json

--- request body ---
{"handle":"qa-44f81364df51","displayName":"QA 44f81364df51","password":"****","region":"eu"}

--- response: 201 in 75 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-997abb16-edea-4940-9a87-6bf91fbe61d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-44f81364df51
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb107001-e1c9-4f7d-b319-559dcf2cb77f","handle":"qa-44f81364df51","displayName":"QA 44f81364df51","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.001510392Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-58fa796f-4844-4f2b-b296-5024c2a7427d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58fa796f-4844-4f2b-b296-5024c2a7427d
Content-Type: application/json

--- request body ---
{"handle":"qa-3a017568e0a3","displayName":"QA 3a017568e0a3","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-58fa796f-4844-4f2b-b296-5024c2a7427d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Location: /v1/accounts/qa-3a017568e0a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d28e540b-9744-4367-a68f-2de69aa747fb","handle":"qa-3a017568e0a3","displayName":"QA 3a017568e0a3","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.072563793Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-99d9b2f8-5c86-4f3e-ae2f-b779dd42b82a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99d9b2f8-5c86-4f3e-ae2f-b779dd42b82a
Content-Type: application/json

--- request body ---
{"handle":"qa-44f81364df51","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-99d9b2f8-5c86-4f3e-ae2f-b779dd42b82a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb107001-e1c9-4f7d-b319-559dcf2cb77f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-023b6c60-929b-4f5b-973c-a10d5f46a6b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-023b6c60-929b-4f5b-973c-a10d5f46a6b6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3a017568e0a3","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-023b6c60-929b-4f5b-973c-a10d5f46a6b6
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
Location: /v1/conversations/cnv_7f0c0fe5-6b1c-4717-b83c-030e1f260e87
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7f0c0fe5-6b1c-4717-b83c-030e1f260e87","subject":"Error contract","status":"open","region":"eu","participants":["qa-44f81364df51","qa-3a017568e0a3"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.118368920Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-596a5c3f-34b5-4288-a348-f966b1e4552b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-596a5c3f-34b5-4288-a348-f966b1e4552b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-596a5c3f-34b5-4288-a348-f966b1e4552b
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-596a5c3f-34b5-4288-a348-f966b1e4552b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c269501f-c05d-4926-b461-69d39fa49fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c269501f-c05d-4926-b461-69d39fa49fd9
Content-Type: application/json

--- request body ---
{"handle":"qa-3a017568e0a3","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c269501f-c05d-4926-b461-69d39fa49fd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d28e540b-9744-4367-a68f-2de69aa747fb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f37b3fc-250e-4702-a627-34b069c68320

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f37b3fc-250e-4702-a627-34b069c68320
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f37b3fc-250e-4702-a627-34b069c68320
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
correlation: qa-70b5ea1b-7a39-48c0-ab6d-b7597d55592d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70b5ea1b-7a39-48c0-ab6d-b7597d55592d
Content-Type: application/json

--- request body ---
{"handle":"qa-3a017568e0a3","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70b5ea1b-7a39-48c0-ab6d-b7597d55592d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70b5ea1b-7a39-48c0-ab6d-b7597d55592d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb220945-5da0-4bbd-9e7e-c090f6177ac7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb220945-5da0-4bbd-9e7e-c090f6177ac7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb220945-5da0-4bbd-9e7e-c090f6177ac7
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
correlation: qa-aec363f4-def0-4212-9662-b92e26d7fa22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aec363f4-def0-4212-9662-b92e26d7fa22
Content-Type: application/json

--- request body ---
{"handle":"qa-44f81364df51","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aec363f4-def0-4212-9662-b92e26d7fa22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aec363f4-def0-4212-9662-b92e26d7fa22"}
```
