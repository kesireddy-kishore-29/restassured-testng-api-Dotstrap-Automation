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
| 1 | `POST /v1/accounts` | 201 | 358 | `qa-b0fe82ff-d901-4117-ae9b-d51bca14c1cf` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-3bc587ff-3438-46ff-9a9e-fa57421c19d8` |
| 3 | `GET /v1/accounts/me` | 200 | 16 | `qa-3b245802-c9c2-4c5d-b9d9-23ec6a7364be` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-6ec8a40d-3ba1-4aff-beaa-f1510aed56d1` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-b09e411b-fbaf-4514-962a-5cfe4edda926` |
| 6 | `GET /v1/accounts/me` | 401 | 7 | `qa-bb1bb0a5-fadc-4a86-adf8-efa5ef1976a3` |
| 7 | `GET /v1/accounts/me` | 401 | 5 | `qa-b1341120-be7c-4f62-a05a-98635766d8c5` |
| 8 | `POST /v1/auth/token` | 200 | 16 | `qa-eaa88835-4def-43c2-ab17-7957bbf86f09` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c4d66310-cc09-4d5d-9092-69c29b91ddc1` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-e229a576-42cc-4727-93ae-cedb465d7fde` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b0fe82ff-d901-4117-ae9b-d51bca14c1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0fe82ff-d901-4117-ae9b-d51bca14c1cf
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf763fa4dde","displayName":"QA ccf763fa4dde","password":"****","region":"eu"}

--- response: 201 in 358 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0fe82ff-d901-4117-ae9b-d51bca14c1cf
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
Location: /v1/accounts/qa-ccf763fa4dde
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91","handle":"qa-ccf763fa4dde","displayName":"QA ccf763fa4dde","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.731467630Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3bc587ff-3438-46ff-9a9e-fa57421c19d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bc587ff-3438-46ff-9a9e-fa57421c19d8
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf763fa4dde","password":"****","ttlSeconds":1}

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bc587ff-3438-46ff-9a9e-fa57421c19d8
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
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b245802-c9c2-4c5d-b9d9-23ec6a7364be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b245802-c9c2-4c5d-b9d9-23ec6a7364be
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b245802-c9c2-4c5d-b9d9-23ec6a7364be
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

{"id":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91","handle":"qa-ccf763fa4dde","displayName":"QA ccf763fa4dde","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.731467630Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ec8a40d-3ba1-4aff-beaa-f1510aed56d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ec8a40d-3ba1-4aff-beaa-f1510aed56d1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ec8a40d-3ba1-4aff-beaa-f1510aed56d1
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

{"id":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91","handle":"qa-ccf763fa4dde","displayName":"QA ccf763fa4dde","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.731467630Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-b09e411b-fbaf-4514-962a-5cfe4edda926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09e411b-fbaf-4514-962a-5cfe4edda926
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b09e411b-fbaf-4514-962a-5cfe4edda926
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

{"id":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91","handle":"qa-ccf763fa4dde","displayName":"QA ccf763fa4dde","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.731467630Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb1bb0a5-fadc-4a86-adf8-efa5ef1976a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1bb0a5-fadc-4a86-adf8-efa5ef1976a3
Content-Type: application/json

--- response: 401 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb1bb0a5-fadc-4a86-adf8-efa5ef1976a3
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-bb1bb0a5-fadc-4a86-adf8-efa5ef1976a3"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1341120-be7c-4f62-a05a-98635766d8c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1341120-be7c-4f62-a05a-98635766d8c5
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1341120-be7c-4f62-a05a-98635766d8c5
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-b1341120-be7c-4f62-a05a-98635766d8c5"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-eaa88835-4def-43c2-ab17-7957bbf86f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaa88835-4def-43c2-ab17-7957bbf86f09
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf763fa4dde","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaa88835-4def-43c2-ab17-7957bbf86f09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5978b568-b3c3-4bd7-969e-2d26370cfd91"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4d66310-cc09-4d5d-9092-69c29b91ddc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4d66310-cc09-4d5d-9092-69c29b91ddc1
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4d66310-cc09-4d5d-9092-69c29b91ddc1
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
correlation: qa-e229a576-42cc-4727-93ae-cedb465d7fde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e229a576-42cc-4727-93ae-cedb465d7fde
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf763fa4dde","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e229a576-42cc-4727-93ae-cedb465d7fde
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e229a576-42cc-4727-93ae-cedb465d7fde"}
```
