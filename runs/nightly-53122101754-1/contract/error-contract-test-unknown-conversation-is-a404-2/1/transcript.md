# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-c69b263d-ad34-4c0f-9b20-9f70642178f5` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-9c3cb35c-cf3c-4fc9-bba3-3cffe4dc1c0c` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 19 | `qa-035d4b97-b4ea-4586-a80c-98f1c801f9e1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-7bbb3d2a-afae-4354-ae32-9d079091cb46` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-4fe1d58d-b90c-4ffa-a4a9-d49d1dbcf8f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c69b263d-ad34-4c0f-9b20-9f70642178f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c69b263d-ad34-4c0f-9b20-9f70642178f5
Content-Type: application/json

--- request body ---
{"handle":"qa-010f2399a435","displayName":"QA 010f2399a435","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c69b263d-ad34-4c0f-9b20-9f70642178f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Location: /v1/accounts/qa-010f2399a435
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f540636-45b6-42b8-befe-ef5db23c8bb3","handle":"qa-010f2399a435","displayName":"QA 010f2399a435","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.021350141Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9c3cb35c-cf3c-4fc9-bba3-3cffe4dc1c0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c3cb35c-cf3c-4fc9-bba3-3cffe4dc1c0c
Content-Type: application/json

--- request body ---
{"handle":"qa-010f2399a435","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c3cb35c-cf3c-4fc9-bba3-3cffe4dc1c0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f540636-45b6-42b8-befe-ef5db23c8bb3"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-035d4b97-b4ea-4586-a80c-98f1c801f9e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-035d4b97-b4ea-4586-a80c-98f1c801f9e1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-035d4b97-b4ea-4586-a80c-98f1c801f9e1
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-035d4b97-b4ea-4586-a80c-98f1c801f9e1"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7bbb3d2a-afae-4354-ae32-9d079091cb46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bbb3d2a-afae-4354-ae32-9d079091cb46
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7bbb3d2a-afae-4354-ae32-9d079091cb46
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
correlation: qa-4fe1d58d-b90c-4ffa-a4a9-d49d1dbcf8f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fe1d58d-b90c-4ffa-a4a9-d49d1dbcf8f7
Content-Type: application/json

--- request body ---
{"handle":"qa-010f2399a435","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fe1d58d-b90c-4ffa-a4a9-d49d1dbcf8f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4fe1d58d-b90c-4ffa-a4a9-d49d1dbcf8f7"}
```
