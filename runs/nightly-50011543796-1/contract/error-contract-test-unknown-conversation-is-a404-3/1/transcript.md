# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-8bebda76-f19d-4290-9f4f-e9098120dde1` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-74734d7f-55eb-45ad-b3aa-642ccf6a0660` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 24 | `qa-6f6cabc9-ceee-4112-bdd7-1c331f8a38c7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-8f13d4dd-180a-4e20-8f6f-495d5de014f7` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-6411344b-fea3-4a89-8bfc-c1a95a89eba7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bebda76-f19d-4290-9f4f-e9098120dde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bebda76-f19d-4290-9f4f-e9098120dde1
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a2ee70846b","displayName":"QA c9a2ee70846b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bebda76-f19d-4290-9f4f-e9098120dde1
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
Location: /v1/accounts/qa-c9a2ee70846b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca28ad05-2dd7-48a4-90a8-85c1a5aae9d4","handle":"qa-c9a2ee70846b","displayName":"QA c9a2ee70846b","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.895556596Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-74734d7f-55eb-45ad-b3aa-642ccf6a0660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74734d7f-55eb-45ad-b3aa-642ccf6a0660
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a2ee70846b","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-74734d7f-55eb-45ad-b3aa-642ccf6a0660
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca28ad05-2dd7-48a4-90a8-85c1a5aae9d4"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-6f6cabc9-ceee-4112-bdd7-1c331f8a38c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f6cabc9-ceee-4112-bdd7-1c331f8a38c7
Content-Type: application/json

--- response: 404 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f6cabc9-ceee-4112-bdd7-1c331f8a38c7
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-6f6cabc9-ceee-4112-bdd7-1c331f8a38c7"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f13d4dd-180a-4e20-8f6f-495d5de014f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f13d4dd-180a-4e20-8f6f-495d5de014f7
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f13d4dd-180a-4e20-8f6f-495d5de014f7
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
correlation: qa-6411344b-fea3-4a89-8bfc-c1a95a89eba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6411344b-fea3-4a89-8bfc-c1a95a89eba7
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a2ee70846b","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6411344b-fea3-4a89-8bfc-c1a95a89eba7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6411344b-fea3-4a89-8bfc-c1a95a89eba7"}
```
