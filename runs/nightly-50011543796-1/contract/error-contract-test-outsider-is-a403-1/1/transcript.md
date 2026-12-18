# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 544 | `qa-f96514e9-81cd-4f74-8202-aa547c31a4c1` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-76d94eef-c411-48c3-af3b-9ae7495cceac` |
| 3 | `POST /v1/accounts` | 201 | 57 | `qa-19dab4c0-470c-450a-b882-efa0786b8c37` |
| 4 | `POST /v1/auth/token` | 200 | 45 | `qa-5c80790c-0e9b-4b5a-bf8e-75267a857cfb` |
| 5 | `POST /v1/conversations` | 201 | 74 | `qa-7d8194c7-1199-4ad4-9f43-0c6422fe3e3f` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-0fcfb71a-6610-4b43-905c-fcc45f687689` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 25 | `qa-e9e18a92-348c-4e64-90b3-2a3199b3e7e0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-98748563-5753-4396-a312-cf637d69dc1c` |
| 9 | `POST /v1/auth/token` | 401 | 22 | `qa-43e79d0b-e997-45e2-aa7b-b242116abc78` |
| 10 | `POST /v1/auth/token` | 200 | 49 | `qa-fb282eeb-e398-4e6d-b252-5fa5ceb148d2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-34f3c61f-4f73-4bbf-a371-8c13aaf582b1` |
| 12 | `POST /v1/auth/token` | 401 | 31 | `qa-d3e8c532-6db3-40b8-bdaf-d2154cfaa353` |
| 13 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-cb319645-1fa5-4768-9e60-35270e8f3ced` |
| 14 | `POST /v1/auth/token` | 401 | 35 | `qa-414042f9-b43d-4edd-9ec5-819281081b39` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f96514e9-81cd-4f74-8202-aa547c31a4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f96514e9-81cd-4f74-8202-aa547c31a4c1
Content-Type: application/json

--- request body ---
{"handle":"qa-6ee6501bb492","displayName":"QA 6ee6501bb492","password":"****","region":"eu"}

--- response: 201 in 544 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f96514e9-81cd-4f74-8202-aa547c31a4c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-6ee6501bb492
X-Served-Region: eu
Content-Length: 181

{"id":"acc_279a5d35-5a25-4597-827e-aec1fc462a7c","handle":"qa-6ee6501bb492","displayName":"QA 6ee6501bb492","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.095390735Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-76d94eef-c411-48c3-af3b-9ae7495cceac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76d94eef-c411-48c3-af3b-9ae7495cceac
Content-Type: application/json

--- request body ---
{"handle":"qa-79e8eb62787e","displayName":"QA 79e8eb62787e","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-76d94eef-c411-48c3-af3b-9ae7495cceac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-79e8eb62787e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8b94540-ee99-4105-afbe-6890b578fe4a","handle":"qa-79e8eb62787e","displayName":"QA 79e8eb62787e","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.767112491Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-19dab4c0-470c-450a-b882-efa0786b8c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19dab4c0-470c-450a-b882-efa0786b8c37
Content-Type: application/json

--- request body ---
{"handle":"qa-f526bae1706c","displayName":"QA f526bae1706c","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-19dab4c0-470c-450a-b882-efa0786b8c37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-f526bae1706c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd3c24d0-114a-48ff-8806-97fb03bcf676","handle":"qa-f526bae1706c","displayName":"QA f526bae1706c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.883366487Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5c80790c-0e9b-4b5a-bf8e-75267a857cfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c80790c-0e9b-4b5a-bf8e-75267a857cfb
Content-Type: application/json

--- request body ---
{"handle":"qa-6ee6501bb492","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c80790c-0e9b-4b5a-bf8e-75267a857cfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_279a5d35-5a25-4597-827e-aec1fc462a7c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7d8194c7-1199-4ad4-9f43-0c6422fe3e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d8194c7-1199-4ad4-9f43-0c6422fe3e3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-79e8eb62787e","subject":"Error contract","message":"Hi"}

--- response: 201 in 74 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d8194c7-1199-4ad4-9f43-0c6422fe3e3f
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
Location: /v1/conversations/cnv_c9823d1c-d932-4865-84e5-86d20cf84b3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c9823d1c-d932-4865-84e5-86d20cf84b3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-6ee6501bb492","qa-79e8eb62787e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.047160951Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0fcfb71a-6610-4b43-905c-fcc45f687689

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fcfb71a-6610-4b43-905c-fcc45f687689
Content-Type: application/json

--- request body ---
{"handle":"qa-f526bae1706c","password":"****"}

--- response: 200 in 57 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fcfb71a-6610-4b43-905c-fcc45f687689
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd3c24d0-114a-48ff-8806-97fb03bcf676"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c9823d1c-d932-4865-84e5-86d20cf84b3a/messages
correlation: qa-e9e18a92-348c-4e64-90b3-2a3199b3e7e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e18a92-348c-4e64-90b3-2a3199b3e7e0
Content-Type: application/json

--- response: 403 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9e18a92-348c-4e64-90b3-2a3199b3e7e0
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c9823d1c-d932-4865-84e5-86d20cf84b3a/messages","correlationId":"qa-e9e18a92-348c-4e64-90b3-2a3199b3e7e0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98748563-5753-4396-a312-cf637d69dc1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98748563-5753-4396-a312-cf637d69dc1c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98748563-5753-4396-a312-cf637d69dc1c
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-43e79d0b-e997-45e2-aa7b-b242116abc78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e79d0b-e997-45e2-aa7b-b242116abc78
Content-Type: application/json

--- request body ---
{"handle":"qa-f526bae1706c","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43e79d0b-e997-45e2-aa7b-b242116abc78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43e79d0b-e997-45e2-aa7b-b242116abc78"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fb282eeb-e398-4e6d-b252-5fa5ceb148d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb282eeb-e398-4e6d-b252-5fa5ceb148d2
Content-Type: application/json

--- request body ---
{"handle":"qa-79e8eb62787e","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb282eeb-e398-4e6d-b252-5fa5ceb148d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8b94540-ee99-4105-afbe-6890b578fe4a"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34f3c61f-4f73-4bbf-a371-8c13aaf582b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f3c61f-4f73-4bbf-a371-8c13aaf582b1
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34f3c61f-4f73-4bbf-a371-8c13aaf582b1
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d3e8c532-6db3-40b8-bdaf-d2154cfaa353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e8c532-6db3-40b8-bdaf-d2154cfaa353
Content-Type: application/json

--- request body ---
{"handle":"qa-79e8eb62787e","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3e8c532-6db3-40b8-bdaf-d2154cfaa353
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3e8c532-6db3-40b8-bdaf-d2154cfaa353"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb319645-1fa5-4768-9e60-35270e8f3ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb319645-1fa5-4768-9e60-35270e8f3ced
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb319645-1fa5-4768-9e60-35270e8f3ced
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-414042f9-b43d-4edd-9ec5-819281081b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-414042f9-b43d-4edd-9ec5-819281081b39
Content-Type: application/json

--- request body ---
{"handle":"qa-6ee6501bb492","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-414042f9-b43d-4edd-9ec5-819281081b39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-414042f9-b43d-4edd-9ec5-819281081b39"}
```
