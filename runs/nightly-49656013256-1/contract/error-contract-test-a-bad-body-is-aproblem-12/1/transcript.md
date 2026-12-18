# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-c899833c-4047-4ef5-ba81-21a4143cb76a` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-0c61fecd-261e-4c03-a9e8-c350226255cd` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-759540de-872b-4845-b2d3-f8e97fda8abe` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-6bd0b75b-b54a-4336-93d2-f30ce931553a` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 22 | `qa-f25f4d13-3fb3-4ab4-adad-de036510dada` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-7bbd97ab-8acf-4e4f-be3a-94219d31bccd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-70de36de-a3cc-4352-b64f-5860821e45f0` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-bb15acfd-f9bb-4321-9f48-642715a113e3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a8f9ad97-381a-487f-9b89-c0622bd77b23` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-e89531e7-2994-44df-816b-029052dc2a89` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c899833c-4047-4ef5-ba81-21a4143cb76a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c899833c-4047-4ef5-ba81-21a4143cb76a
Content-Type: application/json

--- request body ---
{"handle":"qa-1e22b5b33c73","displayName":"QA 1e22b5b33c73","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c899833c-4047-4ef5-ba81-21a4143cb76a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Location: /v1/accounts/qa-1e22b5b33c73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76cb25ec-95cf-4503-9582-7185c20e4d64","handle":"qa-1e22b5b33c73","displayName":"QA 1e22b5b33c73","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.638028688Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0c61fecd-261e-4c03-a9e8-c350226255cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c61fecd-261e-4c03-a9e8-c350226255cd
Content-Type: application/json

--- request body ---
{"handle":"qa-e0b374e54e57","displayName":"QA e0b374e54e57","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c61fecd-261e-4c03-a9e8-c350226255cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-e0b374e54e57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2a13ec0-d11d-42c8-8106-9a454cfd15a9","handle":"qa-e0b374e54e57","displayName":"QA e0b374e54e57","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.687726606Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-759540de-872b-4845-b2d3-f8e97fda8abe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-759540de-872b-4845-b2d3-f8e97fda8abe
Content-Type: application/json

--- request body ---
{"handle":"qa-1e22b5b33c73","password":"****"}

--- response: 200 in 58 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-759540de-872b-4845-b2d3-f8e97fda8abe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76cb25ec-95cf-4503-9582-7185c20e4d64"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6bd0b75b-b54a-4336-93d2-f30ce931553a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bd0b75b-b54a-4336-93d2-f30ce931553a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e0b374e54e57","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bd0b75b-b54a-4336-93d2-f30ce931553a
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
Location: /v1/conversations/cnv_1ac889fb-1a19-404e-a0c9-3fdc36326015
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1ac889fb-1a19-404e-a0c9-3fdc36326015","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e22b5b33c73","qa-e0b374e54e57"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.780261950Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1ac889fb-1a19-404e-a0c9-3fdc36326015/messages
correlation: qa-f25f4d13-3fb3-4ab4-adad-de036510dada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f25f4d13-3fb3-4ab4-adad-de036510dada
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f25f4d13-3fb3-4ab4-adad-de036510dada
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_1ac889fb-1a19-404e-a0c9-3fdc36326015/messages","correlationId":"qa-f25f4d13-3fb3-4ab4-adad-de036510dada"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7bbd97ab-8acf-4e4f-be3a-94219d31bccd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bbd97ab-8acf-4e4f-be3a-94219d31bccd
Content-Type: application/json

--- request body ---
{"handle":"qa-e0b374e54e57","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bbd97ab-8acf-4e4f-be3a-94219d31bccd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2a13ec0-d11d-42c8-8106-9a454cfd15a9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70de36de-a3cc-4352-b64f-5860821e45f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70de36de-a3cc-4352-b64f-5860821e45f0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70de36de-a3cc-4352-b64f-5860821e45f0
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
correlation: qa-bb15acfd-f9bb-4321-9f48-642715a113e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb15acfd-f9bb-4321-9f48-642715a113e3
Content-Type: application/json

--- request body ---
{"handle":"qa-e0b374e54e57","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb15acfd-f9bb-4321-9f48-642715a113e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb15acfd-f9bb-4321-9f48-642715a113e3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8f9ad97-381a-487f-9b89-c0622bd77b23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8f9ad97-381a-487f-9b89-c0622bd77b23
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8f9ad97-381a-487f-9b89-c0622bd77b23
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
correlation: qa-e89531e7-2994-44df-816b-029052dc2a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e89531e7-2994-44df-816b-029052dc2a89
Content-Type: application/json

--- request body ---
{"handle":"qa-1e22b5b33c73","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e89531e7-2994-44df-816b-029052dc2a89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e89531e7-2994-44df-816b-029052dc2a89"}
```
