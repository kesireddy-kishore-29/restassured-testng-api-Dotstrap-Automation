# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-348ea46f-97ee-4692-a0cc-20e26dd4ab45` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-0a66c508-36a5-4a79-82bb-a7a22baab825` |
| 3 | `GET /v1/conversations/{id}` | 404 | 27 | `qa-2fe24dad-d590-493e-a39b-d85c21f69edf` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-16b051a9-d174-403a-ad72-0e5ab81c934e` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-c85e7e60-4774-4304-ba6b-40b01c31bd98` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-348ea46f-97ee-4692-a0cc-20e26dd4ab45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-348ea46f-97ee-4692-a0cc-20e26dd4ab45
Content-Type: application/json

--- request body ---
{"handle":"qa-1fd69ff77003","displayName":"QA 1fd69ff77003","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-348ea46f-97ee-4692-a0cc-20e26dd4ab45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Location: /v1/accounts/qa-1fd69ff77003
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3706d33-6282-4bdd-91bc-eb3838dd6c93","handle":"qa-1fd69ff77003","displayName":"QA 1fd69ff77003","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.182964283Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0a66c508-36a5-4a79-82bb-a7a22baab825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a66c508-36a5-4a79-82bb-a7a22baab825
Content-Type: application/json

--- request body ---
{"handle":"qa-1fd69ff77003","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a66c508-36a5-4a79-82bb-a7a22baab825
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3706d33-6282-4bdd-91bc-eb3838dd6c93"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-2fe24dad-d590-493e-a39b-d85c21f69edf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe24dad-d590-493e-a39b-d85c21f69edf
Content-Type: application/json

--- response: 404 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fe24dad-d590-493e-a39b-d85c21f69edf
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-2fe24dad-d590-493e-a39b-d85c21f69edf"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16b051a9-d174-403a-ad72-0e5ab81c934e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b051a9-d174-403a-ad72-0e5ab81c934e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16b051a9-d174-403a-ad72-0e5ab81c934e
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c85e7e60-4774-4304-ba6b-40b01c31bd98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c85e7e60-4774-4304-ba6b-40b01c31bd98
Content-Type: application/json

--- request body ---
{"handle":"qa-1fd69ff77003","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c85e7e60-4774-4304-ba6b-40b01c31bd98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c85e7e60-4774-4304-ba6b-40b01c31bd98"}
```
