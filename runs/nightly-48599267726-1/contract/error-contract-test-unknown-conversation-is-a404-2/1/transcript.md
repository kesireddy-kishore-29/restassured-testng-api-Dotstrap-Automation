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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-a15deaab-d20d-4431-98cb-a1eb01ba532e` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-7945228a-e87e-46ce-a1de-52423e9e1e4f` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 12 | `qa-855777c3-aaaa-4907-ac88-93290575f32d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-16b7ef42-c495-42dc-8741-afdc003cb30b` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-eb155cb1-d51c-4afc-9b72-fcfe543d91c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a15deaab-d20d-4431-98cb-a1eb01ba532e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15deaab-d20d-4431-98cb-a1eb01ba532e
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ea4fbf13c0","displayName":"QA b9ea4fbf13c0","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15deaab-d20d-4431-98cb-a1eb01ba532e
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
Location: /v1/accounts/qa-b9ea4fbf13c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad4ce8c6-ac69-4658-aa68-b63fd6f2a3e7","handle":"qa-b9ea4fbf13c0","displayName":"QA b9ea4fbf13c0","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.393378194Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7945228a-e87e-46ce-a1de-52423e9e1e4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7945228a-e87e-46ce-a1de-52423e9e1e4f
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ea4fbf13c0","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7945228a-e87e-46ce-a1de-52423e9e1e4f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad4ce8c6-ac69-4658-aa68-b63fd6f2a3e7"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-855777c3-aaaa-4907-ac88-93290575f32d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-855777c3-aaaa-4907-ac88-93290575f32d
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-855777c3-aaaa-4907-ac88-93290575f32d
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-855777c3-aaaa-4907-ac88-93290575f32d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16b7ef42-c495-42dc-8741-afdc003cb30b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b7ef42-c495-42dc-8741-afdc003cb30b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16b7ef42-c495-42dc-8741-afdc003cb30b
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
correlation: qa-eb155cb1-d51c-4afc-9b72-fcfe543d91c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb155cb1-d51c-4afc-9b72-fcfe543d91c2
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ea4fbf13c0","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb155cb1-d51c-4afc-9b72-fcfe543d91c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb155cb1-d51c-4afc-9b72-fcfe543d91c2"}
```
