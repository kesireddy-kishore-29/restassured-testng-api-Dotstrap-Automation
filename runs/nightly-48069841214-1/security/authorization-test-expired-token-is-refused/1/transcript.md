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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-e6bd9e23-7aeb-422a-b93a-317564590b84` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-7140f944-4552-4606-be99-875b13d01185` |
| 3 | `GET /v1/accounts/me` | 200 | 11 | `qa-540f358a-69a6-4cda-918c-b5009052468f` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-5242f744-05ec-4d8d-86a4-e283531bf027` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-10b6b652-527f-43cc-b1c1-6e4364d7ac46` |
| 6 | `GET /v1/accounts/me` | 401 | 12 | `qa-d75a8f27-6ce6-4056-bed6-fc779a3ff488` |
| 7 | `GET /v1/accounts/me` | 401 | 6 | `qa-dea94352-a6f0-4701-af8e-9c2ff99dc7a6` |
| 8 | `POST /v1/auth/token` | 200 | 16 | `qa-b3b91190-721a-4b38-ac26-5682baf203b1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-4cd50064-d5eb-49be-b2f7-e568aa3d0bc6` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-5d4427ea-dca6-4955-ab66-b26012a7cb22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6bd9e23-7aeb-422a-b93a-317564590b84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6bd9e23-7aeb-422a-b93a-317564590b84
Content-Type: application/json

--- request body ---
{"handle":"qa-9a50d68f8959","displayName":"QA 9a50d68f8959","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6bd9e23-7aeb-422a-b93a-317564590b84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-9a50d68f8959
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8","handle":"qa-9a50d68f8959","displayName":"QA 9a50d68f8959","region":"eu","role":"user","createdAt":"2026-12-08T13:25:23.007944283Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7140f944-4552-4606-be99-875b13d01185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7140f944-4552-4606-be99-875b13d01185
Content-Type: application/json

--- request body ---
{"handle":"qa-9a50d68f8959","password":"****","ttlSeconds":1}

--- response: 200 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7140f944-4552-4606-be99-875b13d01185
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-540f358a-69a6-4cda-918c-b5009052468f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540f358a-69a6-4cda-918c-b5009052468f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-540f358a-69a6-4cda-918c-b5009052468f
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

{"id":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8","handle":"qa-9a50d68f8959","displayName":"QA 9a50d68f8959","region":"eu","role":"user","createdAt":"2026-12-08T13:25:23.007944283Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5242f744-05ec-4d8d-86a4-e283531bf027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5242f744-05ec-4d8d-86a4-e283531bf027
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5242f744-05ec-4d8d-86a4-e283531bf027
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

{"id":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8","handle":"qa-9a50d68f8959","displayName":"QA 9a50d68f8959","region":"eu","role":"user","createdAt":"2026-12-08T13:25:23.007944283Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-10b6b652-527f-43cc-b1c1-6e4364d7ac46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10b6b652-527f-43cc-b1c1-6e4364d7ac46
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-10b6b652-527f-43cc-b1c1-6e4364d7ac46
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

{"id":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8","handle":"qa-9a50d68f8959","displayName":"QA 9a50d68f8959","region":"eu","role":"user","createdAt":"2026-12-08T13:25:23.007944283Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-d75a8f27-6ce6-4056-bed6-fc779a3ff488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d75a8f27-6ce6-4056-bed6-fc779a3ff488
Content-Type: application/json

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d75a8f27-6ce6-4056-bed6-fc779a3ff488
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-d75a8f27-6ce6-4056-bed6-fc779a3ff488"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-dea94352-a6f0-4701-af8e-9c2ff99dc7a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dea94352-a6f0-4701-af8e-9c2ff99dc7a6
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dea94352-a6f0-4701-af8e-9c2ff99dc7a6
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-dea94352-a6f0-4701-af8e-9c2ff99dc7a6"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-b3b91190-721a-4b38-ac26-5682baf203b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b91190-721a-4b38-ac26-5682baf203b1
Content-Type: application/json

--- request body ---
{"handle":"qa-9a50d68f8959","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3b91190-721a-4b38-ac26-5682baf203b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f7adf1b-4487-4f9d-9bec-d7f08d1c57f8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cd50064-d5eb-49be-b2f7-e568aa3d0bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cd50064-d5eb-49be-b2f7-e568aa3d0bc6
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cd50064-d5eb-49be-b2f7-e568aa3d0bc6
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
correlation: qa-5d4427ea-dca6-4955-ab66-b26012a7cb22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d4427ea-dca6-4955-ab66-b26012a7cb22
Content-Type: application/json

--- request body ---
{"handle":"qa-9a50d68f8959","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d4427ea-dca6-4955-ab66-b26012a7cb22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d4427ea-dca6-4955-ab66-b26012a7cb22"}
```
