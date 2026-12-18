# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 418 | `qa-c57f2621-04af-4909-992a-7a0b28e6e2b7` |
| 2 | `POST /v1/auth/token` | 200 | 83 | `qa-d0aa822d-ebb8-4553-84f6-cd3069045555` |
| 3 | `GET /v1/accounts/me` | 200 | 20 | `qa-ea086cb9-1d73-4202-bf06-3e7d3735fd32` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-7591325c-560d-4b9d-9763-9014a14c0c34` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-7fc2ef7e-5971-4934-bffd-bf070637273f` |
| 6 | `GET /v1/accounts/me` | 401 | 12 | `qa-42e4985f-175f-4842-b61f-82e47dbbb021` |
| 7 | `GET /v1/accounts/me` | 401 | 10 | `qa-be5718f0-c014-49cc-b66c-ca61c05149a3` |
| 8 | `POST /v1/auth/token` | 200 | 21 | `qa-71e3790f-adfd-49d9-8bc0-4ce4d8493388` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-84f665f8-c2bc-417a-9bfc-2172e27dd2d2` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-5328607c-0fcf-4ea7-a26a-83406e31444f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c57f2621-04af-4909-992a-7a0b28e6e2b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57f2621-04af-4909-992a-7a0b28e6e2b7
Content-Type: application/json

--- request body ---
{"handle":"qa-28bb1e7274b0","displayName":"QA 28bb1e7274b0","password":"****","region":"eu"}

--- response: 201 in 418 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-c57f2621-04af-4909-992a-7a0b28e6e2b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-28bb1e7274b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b","handle":"qa-28bb1e7274b0","displayName":"QA 28bb1e7274b0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.468587669Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d0aa822d-ebb8-4553-84f6-cd3069045555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0aa822d-ebb8-4553-84f6-cd3069045555
Content-Type: application/json

--- request body ---
{"handle":"qa-28bb1e7274b0","password":"****","ttlSeconds":1}

--- response: 200 in 83 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0aa822d-ebb8-4553-84f6-cd3069045555
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea086cb9-1d73-4202-bf06-3e7d3735fd32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea086cb9-1d73-4202-bf06-3e7d3735fd32
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea086cb9-1d73-4202-bf06-3e7d3735fd32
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
Content-Length: 181

{"id":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b","handle":"qa-28bb1e7274b0","displayName":"QA 28bb1e7274b0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.468587669Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7591325c-560d-4b9d-9763-9014a14c0c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7591325c-560d-4b9d-9763-9014a14c0c34
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7591325c-560d-4b9d-9763-9014a14c0c34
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
Content-Length: 181

{"id":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b","handle":"qa-28bb1e7274b0","displayName":"QA 28bb1e7274b0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.468587669Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-7fc2ef7e-5971-4934-bffd-bf070637273f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fc2ef7e-5971-4934-bffd-bf070637273f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fc2ef7e-5971-4934-bffd-bf070637273f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b","handle":"qa-28bb1e7274b0","displayName":"QA 28bb1e7274b0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.468587669Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-42e4985f-175f-4842-b61f-82e47dbbb021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42e4985f-175f-4842-b61f-82e47dbbb021
Content-Type: application/json

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42e4985f-175f-4842-b61f-82e47dbbb021
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-42e4985f-175f-4842-b61f-82e47dbbb021"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-be5718f0-c014-49cc-b66c-ca61c05149a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be5718f0-c014-49cc-b66c-ca61c05149a3
Content-Type: application/json

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be5718f0-c014-49cc-b66c-ca61c05149a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-be5718f0-c014-49cc-b66c-ca61c05149a3"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-71e3790f-adfd-49d9-8bc0-4ce4d8493388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e3790f-adfd-49d9-8bc0-4ce4d8493388
Content-Type: application/json

--- request body ---
{"handle":"qa-28bb1e7274b0","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-71e3790f-adfd-49d9-8bc0-4ce4d8493388
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7abeea34-95fa-4ff5-b33b-cd892adfdb4b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84f665f8-c2bc-417a-9bfc-2172e27dd2d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f665f8-c2bc-417a-9bfc-2172e27dd2d2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84f665f8-c2bc-417a-9bfc-2172e27dd2d2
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-5328607c-0fcf-4ea7-a26a-83406e31444f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5328607c-0fcf-4ea7-a26a-83406e31444f
Content-Type: application/json

--- request body ---
{"handle":"qa-28bb1e7274b0","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5328607c-0fcf-4ea7-a26a-83406e31444f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5328607c-0fcf-4ea7-a26a-83406e31444f"}
```
