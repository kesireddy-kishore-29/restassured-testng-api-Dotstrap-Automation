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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-c20d860b-0a7a-4553-9261-4a7485dc3151` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-6cd92a3a-9393-44c3-973d-8f5b9badf78d` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-116f4f37-693e-46e1-9d09-e891001b7e9b` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-4db830b8-b6be-420a-be5f-fdc873e94e0b` |
| 5 | `POST /v1/auth/token` | 415 | 68 | `qa-cdd36e7d-3385-4e00-91f0-1747f2129b5e` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-9647b839-8309-4cca-ad2e-48e95248fe13` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-409464e3-fd36-46a6-8740-ce42ab7ae140` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-92c292fa-fbbe-4e13-9607-77714ac01e71` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-d99b8f13-02ea-4ed5-94c9-a4dc567afc7a` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-1753144c-e45b-4043-9974-1523e2f2fed1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c20d860b-0a7a-4553-9261-4a7485dc3151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c20d860b-0a7a-4553-9261-4a7485dc3151
Content-Type: application/json

--- request body ---
{"handle":"qa-9242bfea53f4","displayName":"QA 9242bfea53f4","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c20d860b-0a7a-4553-9261-4a7485dc3151
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-9242bfea53f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_50b886fc-1a99-48a9-aa2b-d3df16a53ec4","handle":"qa-9242bfea53f4","displayName":"QA 9242bfea53f4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.215841401Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6cd92a3a-9393-44c3-973d-8f5b9badf78d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cd92a3a-9393-44c3-973d-8f5b9badf78d
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e36a98c189","displayName":"QA c7e36a98c189","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cd92a3a-9393-44c3-973d-8f5b9badf78d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-c7e36a98c189
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03d0655f-accf-4123-b95c-f2241be85ba6","handle":"qa-c7e36a98c189","displayName":"QA c7e36a98c189","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.280448250Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-116f4f37-693e-46e1-9d09-e891001b7e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-116f4f37-693e-46e1-9d09-e891001b7e9b
Content-Type: application/json

--- request body ---
{"handle":"qa-9242bfea53f4","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-116f4f37-693e-46e1-9d09-e891001b7e9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_50b886fc-1a99-48a9-aa2b-d3df16a53ec4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4db830b8-b6be-420a-be5f-fdc873e94e0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db830b8-b6be-420a-be5f-fdc873e94e0b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c7e36a98c189","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-4db830b8-b6be-420a-be5f-fdc873e94e0b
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
Location: /v1/conversations/cnv_c20c2e5e-6b38-4685-9844-ef2a9eef7286
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c20c2e5e-6b38-4685-9844-ef2a9eef7286","subject":"Error contract","status":"open","region":"eu","participants":["qa-9242bfea53f4","qa-c7e36a98c189"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.356803605Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cdd36e7d-3385-4e00-91f0-1747f2129b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd36e7d-3385-4e00-91f0-1747f2129b5e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 68 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdd36e7d-3385-4e00-91f0-1747f2129b5e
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
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-cdd36e7d-3385-4e00-91f0-1747f2129b5e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9647b839-8309-4cca-ad2e-48e95248fe13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9647b839-8309-4cca-ad2e-48e95248fe13
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e36a98c189","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-9647b839-8309-4cca-ad2e-48e95248fe13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03d0655f-accf-4123-b95c-f2241be85ba6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-409464e3-fd36-46a6-8740-ce42ab7ae140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-409464e3-fd36-46a6-8740-ce42ab7ae140
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-409464e3-fd36-46a6-8740-ce42ab7ae140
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
correlation: qa-92c292fa-fbbe-4e13-9607-77714ac01e71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92c292fa-fbbe-4e13-9607-77714ac01e71
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e36a98c189","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92c292fa-fbbe-4e13-9607-77714ac01e71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92c292fa-fbbe-4e13-9607-77714ac01e71"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d99b8f13-02ea-4ed5-94c9-a4dc567afc7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d99b8f13-02ea-4ed5-94c9-a4dc567afc7a
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d99b8f13-02ea-4ed5-94c9-a4dc567afc7a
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
correlation: qa-1753144c-e45b-4043-9974-1523e2f2fed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1753144c-e45b-4043-9974-1523e2f2fed1
Content-Type: application/json

--- request body ---
{"handle":"qa-9242bfea53f4","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1753144c-e45b-4043-9974-1523e2f2fed1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1753144c-e45b-4043-9974-1523e2f2fed1"}
```
