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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-ea3aef48-d2c2-472b-b700-c9813509484d` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-e6935ded-b861-454a-920d-a7e1690e4f3e` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 10 | `qa-b375cad1-a545-41a1-b2a9-c542155ed957` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-66d44ba4-a2a8-4b0e-b6ef-0ebe4c613cae` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-d56be361-cbce-4724-9581-98c5bcd320c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ea3aef48-d2c2-472b-b700-c9813509484d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea3aef48-d2c2-472b-b700-c9813509484d
Content-Type: application/json

--- request body ---
{"handle":"qa-2e6241798c08","displayName":"QA 2e6241798c08","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea3aef48-d2c2-472b-b700-c9813509484d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Location: /v1/accounts/qa-2e6241798c08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f51e425c-448f-49f2-8a4d-db1b0bcf7b35","handle":"qa-2e6241798c08","displayName":"QA 2e6241798c08","region":"eu","role":"user","createdAt":"2026-12-04T03:19:57.076172123Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e6935ded-b861-454a-920d-a7e1690e4f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6935ded-b861-454a-920d-a7e1690e4f3e
Content-Type: application/json

--- request body ---
{"handle":"qa-2e6241798c08","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6935ded-b861-454a-920d-a7e1690e4f3e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f51e425c-448f-49f2-8a4d-db1b0bcf7b35"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-b375cad1-a545-41a1-b2a9-c542155ed957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b375cad1-a545-41a1-b2a9-c542155ed957
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b375cad1-a545-41a1-b2a9-c542155ed957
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-b375cad1-a545-41a1-b2a9-c542155ed957"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66d44ba4-a2a8-4b0e-b6ef-0ebe4c613cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66d44ba4-a2a8-4b0e-b6ef-0ebe4c613cae
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66d44ba4-a2a8-4b0e-b6ef-0ebe4c613cae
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
correlation: qa-d56be361-cbce-4724-9581-98c5bcd320c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d56be361-cbce-4724-9581-98c5bcd320c4
Content-Type: application/json

--- request body ---
{"handle":"qa-2e6241798c08","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d56be361-cbce-4724-9581-98c5bcd320c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d56be361-cbce-4724-9581-98c5bcd320c4"}
```
