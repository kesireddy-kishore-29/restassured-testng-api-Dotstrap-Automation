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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-a2419d5c-2204-4bac-b6b0-9197486394ae` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-3a3438d4-e96f-49f2-8011-885a06612dea` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 6 | `qa-95035af2-00da-4b86-871b-83d6d2ffc84e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ab68c98a-0497-4d74-8fa6-7402b8068a29` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-1e841bba-18e9-4f60-a114-3e769acc38dd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2419d5c-2204-4bac-b6b0-9197486394ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2419d5c-2204-4bac-b6b0-9197486394ae
Content-Type: application/json

--- request body ---
{"handle":"qa-3920d6140dba","displayName":"QA 3920d6140dba","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2419d5c-2204-4bac-b6b0-9197486394ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Location: /v1/accounts/qa-3920d6140dba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4db8aef7-fd90-4139-8ff9-30a5347db9ce","handle":"qa-3920d6140dba","displayName":"QA 3920d6140dba","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.372422159Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3a3438d4-e96f-49f2-8011-885a06612dea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a3438d4-e96f-49f2-8011-885a06612dea
Content-Type: application/json

--- request body ---
{"handle":"qa-3920d6140dba","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a3438d4-e96f-49f2-8011-885a06612dea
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4db8aef7-fd90-4139-8ff9-30a5347db9ce"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-95035af2-00da-4b86-871b-83d6d2ffc84e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95035af2-00da-4b86-871b-83d6d2ffc84e
Content-Type: application/json

--- response: 404 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95035af2-00da-4b86-871b-83d6d2ffc84e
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-95035af2-00da-4b86-871b-83d6d2ffc84e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab68c98a-0497-4d74-8fa6-7402b8068a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab68c98a-0497-4d74-8fa6-7402b8068a29
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab68c98a-0497-4d74-8fa6-7402b8068a29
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
correlation: qa-1e841bba-18e9-4f60-a114-3e769acc38dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e841bba-18e9-4f60-a114-3e769acc38dd
Content-Type: application/json

--- request body ---
{"handle":"qa-3920d6140dba","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e841bba-18e9-4f60-a114-3e769acc38dd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e841bba-18e9-4f60-a114-3e769acc38dd"}
```
