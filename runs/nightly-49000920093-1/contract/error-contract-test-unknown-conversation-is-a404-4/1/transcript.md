# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-79769fa9-841a-4bd3-9312-90111bdf1ba8` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-b8ba8acd-30b5-4ad3-9ec2-46025954f2ce` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 8 | `qa-ee619dd3-dd36-4a71-9cb2-5db0020e719f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4bee213d-de97-45db-9046-6d3d98afb77c` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-9c628929-96ec-4cf8-bb78-1cbd936c5452` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-79769fa9-841a-4bd3-9312-90111bdf1ba8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79769fa9-841a-4bd3-9312-90111bdf1ba8
Content-Type: application/json

--- request body ---
{"handle":"qa-3df1430aa4ee","displayName":"QA 3df1430aa4ee","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-79769fa9-841a-4bd3-9312-90111bdf1ba8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Location: /v1/accounts/qa-3df1430aa4ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d521bf5-65b2-40ff-8341-ba4033d5e473","handle":"qa-3df1430aa4ee","displayName":"QA 3df1430aa4ee","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.534470104Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b8ba8acd-30b5-4ad3-9ec2-46025954f2ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8ba8acd-30b5-4ad3-9ec2-46025954f2ce
Content-Type: application/json

--- request body ---
{"handle":"qa-3df1430aa4ee","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8ba8acd-30b5-4ad3-9ec2-46025954f2ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d521bf5-65b2-40ff-8341-ba4033d5e473"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-ee619dd3-dd36-4a71-9cb2-5db0020e719f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee619dd3-dd36-4a71-9cb2-5db0020e719f
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee619dd3-dd36-4a71-9cb2-5db0020e719f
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-ee619dd3-dd36-4a71-9cb2-5db0020e719f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4bee213d-de97-45db-9046-6d3d98afb77c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bee213d-de97-45db-9046-6d3d98afb77c
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4bee213d-de97-45db-9046-6d3d98afb77c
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
correlation: qa-9c628929-96ec-4cf8-bb78-1cbd936c5452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c628929-96ec-4cf8-bb78-1cbd936c5452
Content-Type: application/json

--- request body ---
{"handle":"qa-3df1430aa4ee","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c628929-96ec-4cf8-bb78-1cbd936c5452
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c628929-96ec-4cf8-bb78-1cbd936c5452"}
```
