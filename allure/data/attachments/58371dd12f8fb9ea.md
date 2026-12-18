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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-d0c5cce5-be59-4138-adf5-d253844675a1` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-4f891990-2cf5-4d76-a989-7ef2fab34fc4` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 22 | `qa-4c3f286b-a64d-465e-84cc-dd91a9e92785` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-08585c6d-0b7a-48a5-a691-c3524c9d4e84` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-a843c8b2-f1a0-4485-a7f9-3512bac35b35` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d0c5cce5-be59-4138-adf5-d253844675a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c5cce5-be59-4138-adf5-d253844675a1
Content-Type: application/json

--- request body ---
{"handle":"qa-070bd24db4df","displayName":"QA 070bd24db4df","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c5cce5-be59-4138-adf5-d253844675a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Location: /v1/accounts/qa-070bd24db4df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d4638d1d-bf52-4176-95b8-151ddcb31cfa","handle":"qa-070bd24db4df","displayName":"QA 070bd24db4df","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.198834470Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4f891990-2cf5-4d76-a989-7ef2fab34fc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f891990-2cf5-4d76-a989-7ef2fab34fc4
Content-Type: application/json

--- request body ---
{"handle":"qa-070bd24db4df","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f891990-2cf5-4d76-a989-7ef2fab34fc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d4638d1d-bf52-4176-95b8-151ddcb31cfa"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-4c3f286b-a64d-465e-84cc-dd91a9e92785

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c3f286b-a64d-465e-84cc-dd91a9e92785
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c3f286b-a64d-465e-84cc-dd91a9e92785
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-4c3f286b-a64d-465e-84cc-dd91a9e92785"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08585c6d-0b7a-48a5-a691-c3524c9d4e84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08585c6d-0b7a-48a5-a691-c3524c9d4e84
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08585c6d-0b7a-48a5-a691-c3524c9d4e84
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
correlation: qa-a843c8b2-f1a0-4485-a7f9-3512bac35b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a843c8b2-f1a0-4485-a7f9-3512bac35b35
Content-Type: application/json

--- request body ---
{"handle":"qa-070bd24db4df","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a843c8b2-f1a0-4485-a7f9-3512bac35b35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a843c8b2-f1a0-4485-a7f9-3512bac35b35"}
```
