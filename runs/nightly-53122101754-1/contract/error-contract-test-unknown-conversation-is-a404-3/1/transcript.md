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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-8b3fabf2-ef47-40e0-ab6b-1476400b4d02` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-2b912ff7-7bee-4c39-b7ac-38cf9fca0536` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 21 | `qa-f275222d-b529-4d39-8c7b-7de35120f2c2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-4c80d9be-5357-4ae2-8edb-233c20fb6d7c` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-6cba87db-5cc3-4f3f-ae6b-ed224de27a95` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b3fabf2-ef47-40e0-ab6b-1476400b4d02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b3fabf2-ef47-40e0-ab6b-1476400b4d02
Content-Type: application/json

--- request body ---
{"handle":"qa-747ce3b75e3e","displayName":"QA 747ce3b75e3e","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b3fabf2-ef47-40e0-ab6b-1476400b4d02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Location: /v1/accounts/qa-747ce3b75e3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1d3d774-3e4d-4839-b2e6-4df3a1ec4885","handle":"qa-747ce3b75e3e","displayName":"QA 747ce3b75e3e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.032425250Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2b912ff7-7bee-4c39-b7ac-38cf9fca0536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b912ff7-7bee-4c39-b7ac-38cf9fca0536
Content-Type: application/json

--- request body ---
{"handle":"qa-747ce3b75e3e","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b912ff7-7bee-4c39-b7ac-38cf9fca0536
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1d3d774-3e4d-4839-b2e6-4df3a1ec4885"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-f275222d-b529-4d39-8c7b-7de35120f2c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f275222d-b529-4d39-8c7b-7de35120f2c2
Content-Type: application/json

--- response: 404 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f275222d-b529-4d39-8c7b-7de35120f2c2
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-f275222d-b529-4d39-8c7b-7de35120f2c2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c80d9be-5357-4ae2-8edb-233c20fb6d7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c80d9be-5357-4ae2-8edb-233c20fb6d7c
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c80d9be-5357-4ae2-8edb-233c20fb6d7c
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
correlation: qa-6cba87db-5cc3-4f3f-ae6b-ed224de27a95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cba87db-5cc3-4f3f-ae6b-ed224de27a95
Content-Type: application/json

--- request body ---
{"handle":"qa-747ce3b75e3e","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cba87db-5cc3-4f3f-ae6b-ed224de27a95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6cba87db-5cc3-4f3f-ae6b-ed224de27a95"}
```
