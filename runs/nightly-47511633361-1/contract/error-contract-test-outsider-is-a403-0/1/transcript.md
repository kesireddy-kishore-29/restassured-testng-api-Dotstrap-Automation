# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-64ab3446-dd21-47fe-bb97-8f4dadf1e28e` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-c5bbb46e-a01d-4c55-a49a-1c586260e393` |
| 3 | `POST /v1/accounts` | 201 | 17 | `qa-f9431e6f-39b5-472d-a917-36315a45fc1e` |
| 4 | `POST /v1/auth/token` | 200 | 22 | `qa-17825072-5006-488a-8ef4-7caec6e064dc` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-a4fab6bb-9591-402b-b54c-32032ddc7ad9` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-8d344f62-15f6-4ec8-9373-b3dbff8e6605` |
| 7 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-949f5631-2847-43c2-b9c3-37932244c960` |
| 8 | `DELETE /v1/accounts/me` | 204 | 58 | `qa-30c64ed2-c920-41a7-90e5-27fc12e8b950` |
| 9 | `POST /v1/auth/token` | 401 | 60 | `qa-0ad88a80-ff81-4e54-a070-cbcca188e9f6` |
| 10 | `POST /v1/auth/token` | 200 | 44 | `qa-a0005028-f0b8-4317-8d59-36bf3438e956` |
| 11 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-bff8efae-5d91-423f-8190-0442208236ee` |
| 12 | `POST /v1/auth/token` | 401 | 29 | `qa-faab4873-7c96-4b18-915d-8fbc43e315de` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-1d5f3a09-9061-4451-aab4-febbecb77898` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-db831d1d-15d2-4a6b-956f-c82460946690` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-64ab3446-dd21-47fe-bb97-8f4dadf1e28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64ab3446-dd21-47fe-bb97-8f4dadf1e28e
Content-Type: application/json

--- request body ---
{"handle":"qa-e1583430b207","displayName":"QA e1583430b207","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-64ab3446-dd21-47fe-bb97-8f4dadf1e28e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-e1583430b207
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8bac2a46-1172-40d4-baf0-f2969fee5054","handle":"qa-e1583430b207","displayName":"QA e1583430b207","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.459322393Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c5bbb46e-a01d-4c55-a49a-1c586260e393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5bbb46e-a01d-4c55-a49a-1c586260e393
Content-Type: application/json

--- request body ---
{"handle":"qa-c464cb17b85a","displayName":"QA c464cb17b85a","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5bbb46e-a01d-4c55-a49a-1c586260e393
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-c464cb17b85a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2daebb1f-5e11-47b7-97e2-876280834304","handle":"qa-c464cb17b85a","displayName":"QA c464cb17b85a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.508511540Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f9431e6f-39b5-472d-a917-36315a45fc1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9431e6f-39b5-472d-a917-36315a45fc1e
Content-Type: application/json

--- request body ---
{"handle":"qa-98aea86d8d81","displayName":"QA 98aea86d8d81","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9431e6f-39b5-472d-a917-36315a45fc1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Location: /v1/accounts/qa-98aea86d8d81
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7519b2b6-4fd8-4aa7-86d0-86943bf07ab1","handle":"qa-98aea86d8d81","displayName":"QA 98aea86d8d81","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.540897949Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-17825072-5006-488a-8ef4-7caec6e064dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17825072-5006-488a-8ef4-7caec6e064dc
Content-Type: application/json

--- request body ---
{"handle":"qa-e1583430b207","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-17825072-5006-488a-8ef4-7caec6e064dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8bac2a46-1172-40d4-baf0-f2969fee5054"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a4fab6bb-9591-402b-b54c-32032ddc7ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4fab6bb-9591-402b-b54c-32032ddc7ad9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c464cb17b85a","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4fab6bb-9591-402b-b54c-32032ddc7ad9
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
Location: /v1/conversations/cnv_2aaeacfb-db05-4cb5-b498-617ec9f93b6d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2aaeacfb-db05-4cb5-b498-617ec9f93b6d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1583430b207","qa-c464cb17b85a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.595509151Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8d344f62-15f6-4ec8-9373-b3dbff8e6605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d344f62-15f6-4ec8-9373-b3dbff8e6605
Content-Type: application/json

--- request body ---
{"handle":"qa-98aea86d8d81","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d344f62-15f6-4ec8-9373-b3dbff8e6605
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7519b2b6-4fd8-4aa7-86d0-86943bf07ab1"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_2aaeacfb-db05-4cb5-b498-617ec9f93b6d
correlation: qa-949f5631-2847-43c2-b9c3-37932244c960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-949f5631-2847-43c2-b9c3-37932244c960
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-949f5631-2847-43c2-b9c3-37932244c960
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2aaeacfb-db05-4cb5-b498-617ec9f93b6d","correlationId":"qa-949f5631-2847-43c2-b9c3-37932244c960"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30c64ed2-c920-41a7-90e5-27fc12e8b950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30c64ed2-c920-41a7-90e5-27fc12e8b950
Content-Type: application/json

--- response: 204 in 58 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30c64ed2-c920-41a7-90e5-27fc12e8b950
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
correlation: qa-0ad88a80-ff81-4e54-a070-cbcca188e9f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ad88a80-ff81-4e54-a070-cbcca188e9f6
Content-Type: application/json

--- request body ---
{"handle":"qa-98aea86d8d81","password":"****"}

--- response: 401 in 60 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ad88a80-ff81-4e54-a070-cbcca188e9f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ad88a80-ff81-4e54-a070-cbcca188e9f6"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a0005028-f0b8-4317-8d59-36bf3438e956

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0005028-f0b8-4317-8d59-36bf3438e956
Content-Type: application/json

--- request body ---
{"handle":"qa-c464cb17b85a","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0005028-f0b8-4317-8d59-36bf3438e956
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2daebb1f-5e11-47b7-97e2-876280834304"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bff8efae-5d91-423f-8190-0442208236ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bff8efae-5d91-423f-8190-0442208236ee
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bff8efae-5d91-423f-8190-0442208236ee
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
correlation: qa-faab4873-7c96-4b18-915d-8fbc43e315de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faab4873-7c96-4b18-915d-8fbc43e315de
Content-Type: application/json

--- request body ---
{"handle":"qa-c464cb17b85a","password":"****"}

--- response: 401 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-faab4873-7c96-4b18-915d-8fbc43e315de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-faab4873-7c96-4b18-915d-8fbc43e315de"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d5f3a09-9061-4451-aab4-febbecb77898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d5f3a09-9061-4451-aab4-febbecb77898
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d5f3a09-9061-4451-aab4-febbecb77898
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-db831d1d-15d2-4a6b-956f-c82460946690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db831d1d-15d2-4a6b-956f-c82460946690
Content-Type: application/json

--- request body ---
{"handle":"qa-e1583430b207","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db831d1d-15d2-4a6b-956f-c82460946690
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db831d1d-15d2-4a6b-956f-c82460946690"}
```
