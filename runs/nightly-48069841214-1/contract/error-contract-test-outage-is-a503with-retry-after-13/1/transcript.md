# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-6fdbf6b9-b870-49e3-a303-4a052913adfc` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-571e4f5d-8b51-4080-a85d-0c83479b064f` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-54859db9-ce08-4d31-b9eb-99a8a1c078d9` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-eaec7fad-ed79-42c0-bb3b-59d382c589fb` |
| 5 | `GET /v1/credits/balance` | 503 | 109 | `qa-bb6642f0-b9f8-4dec-8b9c-6ac023b72c55` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-eb733631-1748-4273-801b-6f83e0ed72be` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-17040f22-3879-4bbc-982f-cec920e3c699` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-dd82584a-17e3-491e-b9d4-cbab94c3ea06` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2cc3eb5a-3147-4c54-8dd1-d51ecb549261` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-194b5e10-9ad7-425a-84c0-a663ca30ffc0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6fdbf6b9-b870-49e3-a303-4a052913adfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fdbf6b9-b870-49e3-a303-4a052913adfc
Content-Type: application/json

--- request body ---
{"handle":"qa-cc9156119565","displayName":"QA cc9156119565","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fdbf6b9-b870-49e3-a303-4a052913adfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Location: /v1/accounts/qa-cc9156119565
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e92b6f4-073c-4083-82d3-64be969625a2","handle":"qa-cc9156119565","displayName":"QA cc9156119565","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.321895420Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-571e4f5d-8b51-4080-a85d-0c83479b064f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-571e4f5d-8b51-4080-a85d-0c83479b064f
Content-Type: application/json

--- request body ---
{"handle":"qa-4a152a2c96d3","displayName":"QA 4a152a2c96d3","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-571e4f5d-8b51-4080-a85d-0c83479b064f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Location: /v1/accounts/qa-4a152a2c96d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_594cb249-f33c-445d-aabc-791105345778","handle":"qa-4a152a2c96d3","displayName":"QA 4a152a2c96d3","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.360373202Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-54859db9-ce08-4d31-b9eb-99a8a1c078d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54859db9-ce08-4d31-b9eb-99a8a1c078d9
Content-Type: application/json

--- request body ---
{"handle":"qa-cc9156119565","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-54859db9-ce08-4d31-b9eb-99a8a1c078d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e92b6f4-073c-4083-82d3-64be969625a2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-eaec7fad-ed79-42c0-bb3b-59d382c589fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaec7fad-ed79-42c0-bb3b-59d382c589fb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4a152a2c96d3","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaec7fad-ed79-42c0-bb3b-59d382c589fb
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
Location: /v1/conversations/cnv_275051ec-1738-48eb-9dc0-659b404ab00c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_275051ec-1738-48eb-9dc0-659b404ab00c","subject":"Error contract","status":"open","region":"eu","participants":["qa-cc9156119565","qa-4a152a2c96d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.418805925Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-bb6642f0-b9f8-4dec-8b9c-6ac023b72c55

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1dcc7603-cf50-4ae0-971b-71b7acc686a0
X-Correlation-Id: qa-bb6642f0-b9f8-4dec-8b9c-6ac023b72c55
Content-Type: application/json

--- response: 503 in 109 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb6642f0-b9f8-4dec-8b9c-6ac023b72c55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-bb6642f0-b9f8-4dec-8b9c-6ac023b72c55"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eb733631-1748-4273-801b-6f83e0ed72be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb733631-1748-4273-801b-6f83e0ed72be
Content-Type: application/json

--- request body ---
{"handle":"qa-4a152a2c96d3","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb733631-1748-4273-801b-6f83e0ed72be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_594cb249-f33c-445d-aabc-791105345778"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17040f22-3879-4bbc-982f-cec920e3c699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17040f22-3879-4bbc-982f-cec920e3c699
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17040f22-3879-4bbc-982f-cec920e3c699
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-dd82584a-17e3-491e-b9d4-cbab94c3ea06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd82584a-17e3-491e-b9d4-cbab94c3ea06
Content-Type: application/json

--- request body ---
{"handle":"qa-4a152a2c96d3","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd82584a-17e3-491e-b9d4-cbab94c3ea06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd82584a-17e3-491e-b9d4-cbab94c3ea06"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cc3eb5a-3147-4c54-8dd1-d51ecb549261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cc3eb5a-3147-4c54-8dd1-d51ecb549261
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cc3eb5a-3147-4c54-8dd1-d51ecb549261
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-194b5e10-9ad7-425a-84c0-a663ca30ffc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-194b5e10-9ad7-425a-84c0-a663ca30ffc0
Content-Type: application/json

--- request body ---
{"handle":"qa-cc9156119565","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-194b5e10-9ad7-425a-84c0-a663ca30ffc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-194b5e10-9ad7-425a-84c0-a663ca30ffc0"}
```
