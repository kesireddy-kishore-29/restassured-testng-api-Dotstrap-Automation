# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-e68436e5-a3d3-499a-acff-04a0a05ac837` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-74ee9014-0244-4067-900a-fb1162555337` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-6edc7c13-fef6-488c-81bd-358cee0ca1d9` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-aac268cc-f17a-41d3-8c36-51a84a0b4ed8` |
| 5 | `POST /v1/auth/token` | 415 | 48 | `qa-433dcb68-01db-4a44-85bc-5276ef4a0805` |
| 6 | `POST /v1/auth/token` | 200 | 66 | `qa-bf245a0b-72b9-493b-a212-0aa2b5ffcc72` |
| 7 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-9a3b95c5-3390-4b7f-b61f-906512d69d7c` |
| 8 | `POST /v1/auth/token` | 401 | 53 | `qa-8b917b50-baa2-40ae-9e0c-975db80da4ec` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-499f9e6b-2f05-403e-8d84-69aa514e6a9c` |
| 10 | `POST /v1/auth/token` | 401 | 76 | `qa-fd7e8736-07ae-45d1-ad63-685b8ae92c98` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e68436e5-a3d3-499a-acff-04a0a05ac837

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e68436e5-a3d3-499a-acff-04a0a05ac837
Content-Type: application/json

--- request body ---
{"handle":"qa-9c9657aa57ee","displayName":"QA 9c9657aa57ee","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e68436e5-a3d3-499a-acff-04a0a05ac837
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-9c9657aa57ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b39b2b10-0daa-4ef4-8177-9b63836fe3da","handle":"qa-9c9657aa57ee","displayName":"QA 9c9657aa57ee","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.345607958Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74ee9014-0244-4067-900a-fb1162555337

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ee9014-0244-4067-900a-fb1162555337
Content-Type: application/json

--- request body ---
{"handle":"qa-eee2a7fd7408","displayName":"QA eee2a7fd7408","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-74ee9014-0244-4067-900a-fb1162555337
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-eee2a7fd7408
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ba10e1a-d083-42e2-88a6-e3b069ac36b6","handle":"qa-eee2a7fd7408","displayName":"QA eee2a7fd7408","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.415112793Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6edc7c13-fef6-488c-81bd-358cee0ca1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6edc7c13-fef6-488c-81bd-358cee0ca1d9
Content-Type: application/json

--- request body ---
{"handle":"qa-9c9657aa57ee","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6edc7c13-fef6-488c-81bd-358cee0ca1d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b39b2b10-0daa-4ef4-8177-9b63836fe3da"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aac268cc-f17a-41d3-8c36-51a84a0b4ed8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac268cc-f17a-41d3-8c36-51a84a0b4ed8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eee2a7fd7408","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-aac268cc-f17a-41d3-8c36-51a84a0b4ed8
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
Location: /v1/conversations/cnv_47311af3-e511-44ee-93dd-956c2f9dd340
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_47311af3-e511-44ee-93dd-956c2f9dd340","subject":"Error contract","status":"open","region":"eu","participants":["qa-9c9657aa57ee","qa-eee2a7fd7408"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.504056489Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-433dcb68-01db-4a44-85bc-5276ef4a0805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-433dcb68-01db-4a44-85bc-5276ef4a0805
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-433dcb68-01db-4a44-85bc-5276ef4a0805
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-433dcb68-01db-4a44-85bc-5276ef4a0805"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf245a0b-72b9-493b-a212-0aa2b5ffcc72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf245a0b-72b9-493b-a212-0aa2b5ffcc72
Content-Type: application/json

--- request body ---
{"handle":"qa-eee2a7fd7408","password":"****"}

--- response: 200 in 66 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf245a0b-72b9-493b-a212-0aa2b5ffcc72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ba10e1a-d083-42e2-88a6-e3b069ac36b6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a3b95c5-3390-4b7f-b61f-906512d69d7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a3b95c5-3390-4b7f-b61f-906512d69d7c
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a3b95c5-3390-4b7f-b61f-906512d69d7c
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
correlation: qa-8b917b50-baa2-40ae-9e0c-975db80da4ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b917b50-baa2-40ae-9e0c-975db80da4ec
Content-Type: application/json

--- request body ---
{"handle":"qa-eee2a7fd7408","password":"****"}

--- response: 401 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b917b50-baa2-40ae-9e0c-975db80da4ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b917b50-baa2-40ae-9e0c-975db80da4ec"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-499f9e6b-2f05-403e-8d84-69aa514e6a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-499f9e6b-2f05-403e-8d84-69aa514e6a9c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-499f9e6b-2f05-403e-8d84-69aa514e6a9c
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
correlation: qa-fd7e8736-07ae-45d1-ad63-685b8ae92c98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd7e8736-07ae-45d1-ad63-685b8ae92c98
Content-Type: application/json

--- request body ---
{"handle":"qa-9c9657aa57ee","password":"****"}

--- response: 401 in 76 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd7e8736-07ae-45d1-ad63-685b8ae92c98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd7e8736-07ae-45d1-ad63-685b8ae92c98"}
```
