# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-b32c97bf-51f3-40e3-9488-0c075763eb3e` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-526658f9-6213-40e2-90b3-8c15ecfedad8` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-6575743d-9b3a-409c-b79a-432a23c34b6f` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-5d1cebc2-760b-409b-bd96-bfb5422288a6` |
| 5 | `POST /v1/auth/token` | 503 | 16 | `qa-93a1084a-20aa-4e19-a345-52dafcad30c0` |
| 6 | `POST /v1/auth/token` | 200 | 64 | `qa-6b7326ec-fe48-4ea2-ad27-22275614df9b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 78 | `qa-f9f28b7c-26c3-46c2-96a5-5c47dacdc0d1` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-bd638406-d7f2-413b-bacc-f8299c48324b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-aa3471cd-d659-42e7-8ad8-fa1c09420c59` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-6d306db0-3b72-4805-a700-0366a538ad1f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b32c97bf-51f3-40e3-9488-0c075763eb3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32c97bf-51f3-40e3-9488-0c075763eb3e
Content-Type: application/json

--- request body ---
{"handle":"qa-48b388c30aa6","displayName":"QA 48b388c30aa6","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b32c97bf-51f3-40e3-9488-0c075763eb3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-48b388c30aa6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47b6202a-f0c4-4582-bc67-105016481673","handle":"qa-48b388c30aa6","displayName":"QA 48b388c30aa6","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.336217561Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-526658f9-6213-40e2-90b3-8c15ecfedad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-526658f9-6213-40e2-90b3-8c15ecfedad8
Content-Type: application/json

--- request body ---
{"handle":"qa-3d27b1994cc6","displayName":"QA 3d27b1994cc6","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-526658f9-6213-40e2-90b3-8c15ecfedad8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d27b1994cc6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e2717eae-786e-481d-a25f-60ffe02cad36","handle":"qa-3d27b1994cc6","displayName":"QA 3d27b1994cc6","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.385102249Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6575743d-9b3a-409c-b79a-432a23c34b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6575743d-9b3a-409c-b79a-432a23c34b6f
Content-Type: application/json

--- request body ---
{"handle":"qa-48b388c30aa6","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6575743d-9b3a-409c-b79a-432a23c34b6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47b6202a-f0c4-4582-bc67-105016481673"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5d1cebc2-760b-409b-bd96-bfb5422288a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d1cebc2-760b-409b-bd96-bfb5422288a6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3d27b1994cc6","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d1cebc2-760b-409b-bd96-bfb5422288a6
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
Location: /v1/conversations/cnv_7efb3297-4162-4660-aa53-b976a0a7bc29
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7efb3297-4162-4660-aa53-b976a0a7bc29","subject":"Error contract","status":"open","region":"eu","participants":["qa-48b388c30aa6","qa-3d27b1994cc6"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.506961869Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-93a1084a-20aa-4e19-a345-52dafcad30c0

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 258ea884-3a97-4e1a-99a9-3e344bab8cc6
X-Correlation-Id: qa-93a1084a-20aa-4e19-a345-52dafcad30c0
Content-Type: application/json

--- request body ---
{"handle":"qa-48b388c30aa6","password":"****"}

--- response: 503 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93a1084a-20aa-4e19-a345-52dafcad30c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-93a1084a-20aa-4e19-a345-52dafcad30c0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6b7326ec-fe48-4ea2-ad27-22275614df9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b7326ec-fe48-4ea2-ad27-22275614df9b
Content-Type: application/json

--- request body ---
{"handle":"qa-3d27b1994cc6","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b7326ec-fe48-4ea2-ad27-22275614df9b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2717eae-786e-481d-a25f-60ffe02cad36"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9f28b7c-26c3-46c2-96a5-5c47dacdc0d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9f28b7c-26c3-46c2-96a5-5c47dacdc0d1
Content-Type: application/json

--- response: 204 in 78 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9f28b7c-26c3-46c2-96a5-5c47dacdc0d1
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
correlation: qa-bd638406-d7f2-413b-bacc-f8299c48324b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd638406-d7f2-413b-bacc-f8299c48324b
Content-Type: application/json

--- request body ---
{"handle":"qa-3d27b1994cc6","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd638406-d7f2-413b-bacc-f8299c48324b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd638406-d7f2-413b-bacc-f8299c48324b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa3471cd-d659-42e7-8ad8-fa1c09420c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa3471cd-d659-42e7-8ad8-fa1c09420c59
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa3471cd-d659-42e7-8ad8-fa1c09420c59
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
correlation: qa-6d306db0-3b72-4805-a700-0366a538ad1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d306db0-3b72-4805-a700-0366a538ad1f
Content-Type: application/json

--- request body ---
{"handle":"qa-48b388c30aa6","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d306db0-3b72-4805-a700-0366a538ad1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d306db0-3b72-4805-a700-0366a538ad1f"}
```
