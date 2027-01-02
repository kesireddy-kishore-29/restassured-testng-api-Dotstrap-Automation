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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-6e7ac996-13ea-4e6e-b421-60c54b47980f` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-f295b5ee-25ac-4f79-9e75-985d19d6e6e2` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 30 | `qa-3bbd502f-6fe9-4cc0-a429-ebea1bbbab28` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3cebc752-957c-42d5-996d-5b7e7f29de19` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-d07383db-b068-49d2-9563-431dae520b2a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6e7ac996-13ea-4e6e-b421-60c54b47980f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e7ac996-13ea-4e6e-b421-60c54b47980f
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b164faeed3","displayName":"QA e5b164faeed3","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e7ac996-13ea-4e6e-b421-60c54b47980f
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
Location: /v1/accounts/qa-e5b164faeed3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ae238b4-c959-4c60-b9e6-2dfa67bb5de8","handle":"qa-e5b164faeed3","displayName":"QA e5b164faeed3","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.012676125Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f295b5ee-25ac-4f79-9e75-985d19d6e6e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f295b5ee-25ac-4f79-9e75-985d19d6e6e2
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b164faeed3","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-f295b5ee-25ac-4f79-9e75-985d19d6e6e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ae238b4-c959-4c60-b9e6-2dfa67bb5de8"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-3bbd502f-6fe9-4cc0-a429-ebea1bbbab28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bbd502f-6fe9-4cc0-a429-ebea1bbbab28
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 30 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3bbd502f-6fe9-4cc0-a429-ebea1bbbab28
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-3bbd502f-6fe9-4cc0-a429-ebea1bbbab28"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3cebc752-957c-42d5-996d-5b7e7f29de19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cebc752-957c-42d5-996d-5b7e7f29de19
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3cebc752-957c-42d5-996d-5b7e7f29de19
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
correlation: qa-d07383db-b068-49d2-9563-431dae520b2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d07383db-b068-49d2-9563-431dae520b2a
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b164faeed3","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d07383db-b068-49d2-9563-431dae520b2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d07383db-b068-49d2-9563-431dae520b2a"}
```
