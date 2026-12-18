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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-c40aab35-210c-4b22-99b0-116c243ba162` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-f834c409-3b06-4cef-b65d-92f043a1dac8` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 16 | `qa-2c49b20d-cff7-40ae-9450-90cb50d701f8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5d45d3a7-ff74-4107-be68-53deed692ebd` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-220710ca-3f8d-4530-8790-8682a5ea7b36` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c40aab35-210c-4b22-99b0-116c243ba162

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c40aab35-210c-4b22-99b0-116c243ba162
Content-Type: application/json

--- request body ---
{"handle":"qa-5eccde93bb6d","displayName":"QA 5eccde93bb6d","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c40aab35-210c-4b22-99b0-116c243ba162
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 5
Location: /v1/accounts/qa-5eccde93bb6d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7513cc06-04ad-432a-9764-3e9fe1c7cee4","handle":"qa-5eccde93bb6d","displayName":"QA 5eccde93bb6d","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.109552206Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f834c409-3b06-4cef-b65d-92f043a1dac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f834c409-3b06-4cef-b65d-92f043a1dac8
Content-Type: application/json

--- request body ---
{"handle":"qa-5eccde93bb6d","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f834c409-3b06-4cef-b65d-92f043a1dac8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7513cc06-04ad-432a-9764-3e9fe1c7cee4"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-2c49b20d-cff7-40ae-9450-90cb50d701f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c49b20d-cff7-40ae-9450-90cb50d701f8
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c49b20d-cff7-40ae-9450-90cb50d701f8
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-2c49b20d-cff7-40ae-9450-90cb50d701f8"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d45d3a7-ff74-4107-be68-53deed692ebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d45d3a7-ff74-4107-be68-53deed692ebd
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d45d3a7-ff74-4107-be68-53deed692ebd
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
correlation: qa-220710ca-3f8d-4530-8790-8682a5ea7b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-220710ca-3f8d-4530-8790-8682a5ea7b36
Content-Type: application/json

--- request body ---
{"handle":"qa-5eccde93bb6d","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-220710ca-3f8d-4530-8790-8682a5ea7b36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-220710ca-3f8d-4530-8790-8682a5ea7b36"}
```
