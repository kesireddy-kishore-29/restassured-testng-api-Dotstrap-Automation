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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-d2e6c7ae-2971-445a-b1a8-5a1329a420ac` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-5ac1e394-9a3f-4d92-8e98-db772b75dcf0` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 10 | `qa-2766e8e1-d455-495e-9d5a-322a3d77657a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-582ca227-5b01-4898-bd58-c75549f0d127` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-272b9d00-c503-41ed-9fd0-ed7530677cb4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d2e6c7ae-2971-445a-b1a8-5a1329a420ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2e6c7ae-2971-445a-b1a8-5a1329a420ac
Content-Type: application/json

--- request body ---
{"handle":"qa-04e28b0906df","displayName":"QA 04e28b0906df","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2e6c7ae-2971-445a-b1a8-5a1329a420ac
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
Location: /v1/accounts/qa-04e28b0906df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55c60818-9941-4d49-b36b-e9130b0549a7","handle":"qa-04e28b0906df","displayName":"QA 04e28b0906df","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.884965604Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5ac1e394-9a3f-4d92-8e98-db772b75dcf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac1e394-9a3f-4d92-8e98-db772b75dcf0
Content-Type: application/json

--- request body ---
{"handle":"qa-04e28b0906df","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ac1e394-9a3f-4d92-8e98-db772b75dcf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55c60818-9941-4d49-b36b-e9130b0549a7"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-2766e8e1-d455-495e-9d5a-322a3d77657a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2766e8e1-d455-495e-9d5a-322a3d77657a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2766e8e1-d455-495e-9d5a-322a3d77657a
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-2766e8e1-d455-495e-9d5a-322a3d77657a"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-582ca227-5b01-4898-bd58-c75549f0d127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-582ca227-5b01-4898-bd58-c75549f0d127
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-582ca227-5b01-4898-bd58-c75549f0d127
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
correlation: qa-272b9d00-c503-41ed-9fd0-ed7530677cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272b9d00-c503-41ed-9fd0-ed7530677cb4
Content-Type: application/json

--- request body ---
{"handle":"qa-04e28b0906df","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-272b9d00-c503-41ed-9fd0-ed7530677cb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-272b9d00-c503-41ed-9fd0-ed7530677cb4"}
```
