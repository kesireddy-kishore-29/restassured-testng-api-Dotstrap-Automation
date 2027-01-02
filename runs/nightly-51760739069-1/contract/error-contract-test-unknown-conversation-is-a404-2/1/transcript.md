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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-e8d2eb33-9f4b-4a77-8b42-3018d763f737` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-1347e432-a533-41b9-8b75-3e054ce9d92e` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 12 | `qa-1f0c74d9-99b6-407a-b1aa-d0c39583d191` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-f6686f0d-6b2d-4d57-828e-5822fe06a234` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-66ad5abf-e57c-43e2-ad12-ad2e045d7e9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e8d2eb33-9f4b-4a77-8b42-3018d763f737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8d2eb33-9f4b-4a77-8b42-3018d763f737
Content-Type: application/json

--- request body ---
{"handle":"qa-e4fba1c6bb0a","displayName":"QA e4fba1c6bb0a","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8d2eb33-9f4b-4a77-8b42-3018d763f737
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-e4fba1c6bb0a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a588baf3-ed5a-4c31-b9b8-ff7608c8cdde","handle":"qa-e4fba1c6bb0a","displayName":"QA e4fba1c6bb0a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.933955383Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1347e432-a533-41b9-8b75-3e054ce9d92e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1347e432-a533-41b9-8b75-3e054ce9d92e
Content-Type: application/json

--- request body ---
{"handle":"qa-e4fba1c6bb0a","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1347e432-a533-41b9-8b75-3e054ce9d92e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a588baf3-ed5a-4c31-b9b8-ff7608c8cdde"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-1f0c74d9-99b6-407a-b1aa-d0c39583d191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f0c74d9-99b6-407a-b1aa-d0c39583d191
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f0c74d9-99b6-407a-b1aa-d0c39583d191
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-1f0c74d9-99b6-407a-b1aa-d0c39583d191"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6686f0d-6b2d-4d57-828e-5822fe06a234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6686f0d-6b2d-4d57-828e-5822fe06a234
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6686f0d-6b2d-4d57-828e-5822fe06a234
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
correlation: qa-66ad5abf-e57c-43e2-ad12-ad2e045d7e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66ad5abf-e57c-43e2-ad12-ad2e045d7e9d
Content-Type: application/json

--- request body ---
{"handle":"qa-e4fba1c6bb0a","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66ad5abf-e57c-43e2-ad12-ad2e045d7e9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66ad5abf-e57c-43e2-ad12-ad2e045d7e9d"}
```
