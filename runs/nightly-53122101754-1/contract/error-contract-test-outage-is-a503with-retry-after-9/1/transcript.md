# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-48fbb8b9-0f82-4bc9-8b41-7994451760b1` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-f4f0b997-57f4-47ad-99ac-67ecc7159e98` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-c299509e-20f4-408b-bf29-82cbd2874796` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-9e249f52-5b6c-4cc3-8a34-9beed29d3b84` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 41 | `qa-c4cf3a1b-fbcc-4357-9786-b06be07fb7d1` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-bbc8e43a-4ef3-44c9-a485-0fb23242aa0b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cb65e2ed-12f1-4c79-922f-3bd99d1d4c8c` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-d99779c9-e433-4b9f-a400-12f026f60013` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c3dd1d56-5663-4b14-8aac-37b78d62cd97` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-14255e8d-338e-4c20-bf73-4c1ce0acd680` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-48fbb8b9-0f82-4bc9-8b41-7994451760b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fbb8b9-0f82-4bc9-8b41-7994451760b1
Content-Type: application/json

--- request body ---
{"handle":"qa-877c869041a8","displayName":"QA 877c869041a8","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-48fbb8b9-0f82-4bc9-8b41-7994451760b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Location: /v1/accounts/qa-877c869041a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80a27db8-f79d-46f2-a12a-98de5c583fb8","handle":"qa-877c869041a8","displayName":"QA 877c869041a8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.593027944Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f4f0b997-57f4-47ad-99ac-67ecc7159e98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4f0b997-57f4-47ad-99ac-67ecc7159e98
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e9baca19c7","displayName":"QA e0e9baca19c7","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4f0b997-57f4-47ad-99ac-67ecc7159e98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-e0e9baca19c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93008b8b-25ee-4f11-bcbe-84bf221a7720","handle":"qa-e0e9baca19c7","displayName":"QA e0e9baca19c7","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.637345913Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c299509e-20f4-408b-bf29-82cbd2874796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c299509e-20f4-408b-bf29-82cbd2874796
Content-Type: application/json

--- request body ---
{"handle":"qa-877c869041a8","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c299509e-20f4-408b-bf29-82cbd2874796
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80a27db8-f79d-46f2-a12a-98de5c583fb8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9e249f52-5b6c-4cc3-8a34-9beed29d3b84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e249f52-5b6c-4cc3-8a34-9beed29d3b84
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e0e9baca19c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e249f52-5b6c-4cc3-8a34-9beed29d3b84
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
Location: /v1/conversations/cnv_9357cfa1-5004-476f-994f-20ba12b75993
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9357cfa1-5004-476f-994f-20ba12b75993","subject":"Error contract","status":"open","region":"eu","participants":["qa-877c869041a8","qa-e0e9baca19c7"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.750621043Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9357cfa1-5004-476f-994f-20ba12b75993/messages
correlation: qa-c4cf3a1b-fbcc-4357-9786-b06be07fb7d1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f7b1b7e0-1fb3-4b94-b86d-83db3be934f2
X-Correlation-Id: qa-c4cf3a1b-fbcc-4357-9786-b06be07fb7d1
Content-Type: application/json

--- response: 503 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4cf3a1b-fbcc-4357-9786-b06be07fb7d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9357cfa1-5004-476f-994f-20ba12b75993/messages","correlationId":"qa-c4cf3a1b-fbcc-4357-9786-b06be07fb7d1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bbc8e43a-4ef3-44c9-a485-0fb23242aa0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc8e43a-4ef3-44c9-a485-0fb23242aa0b
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e9baca19c7","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbc8e43a-4ef3-44c9-a485-0fb23242aa0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93008b8b-25ee-4f11-bcbe-84bf221a7720"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb65e2ed-12f1-4c79-922f-3bd99d1d4c8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb65e2ed-12f1-4c79-922f-3bd99d1d4c8c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb65e2ed-12f1-4c79-922f-3bd99d1d4c8c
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
correlation: qa-d99779c9-e433-4b9f-a400-12f026f60013

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d99779c9-e433-4b9f-a400-12f026f60013
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e9baca19c7","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d99779c9-e433-4b9f-a400-12f026f60013
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d99779c9-e433-4b9f-a400-12f026f60013"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3dd1d56-5663-4b14-8aac-37b78d62cd97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3dd1d56-5663-4b14-8aac-37b78d62cd97
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3dd1d56-5663-4b14-8aac-37b78d62cd97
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
correlation: qa-14255e8d-338e-4c20-bf73-4c1ce0acd680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14255e8d-338e-4c20-bf73-4c1ce0acd680
Content-Type: application/json

--- request body ---
{"handle":"qa-877c869041a8","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14255e8d-338e-4c20-bf73-4c1ce0acd680
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14255e8d-338e-4c20-bf73-4c1ce0acd680"}
```
