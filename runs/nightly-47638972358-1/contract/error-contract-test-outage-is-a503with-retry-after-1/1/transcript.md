# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-83ec35e7-b0c2-4669-ab03-19e7dc16b898` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-9131a689-9a12-4836-bf94-c15197898f7c` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-22b469da-4b08-45a8-915b-bd6e9dad3d72` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-0062379e-6a68-4d0c-a46b-f6f56a27de6b` |
| 5 | `POST /v1/accounts` | 503 | 22 | `qa-9f5af9c4-01f9-4c5f-bdb4-02f25eeee79f` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-8bd15c0c-7939-4bc4-b4e8-a6d00e221c12` |
| 7 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-b3ed3ce3-17bd-4f68-81ed-de972c349a2f` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-a3eb897b-a031-414f-b82b-31df324bd393` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f7491af8-5530-4a66-b4de-955b2ba5858e` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-9cd65078-b689-46e3-8fda-3028316b4822` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-83ec35e7-b0c2-4669-ab03-19e7dc16b898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ec35e7-b0c2-4669-ab03-19e7dc16b898
Content-Type: application/json

--- request body ---
{"handle":"qa-50673252da7b","displayName":"QA 50673252da7b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-83ec35e7-b0c2-4669-ab03-19e7dc16b898
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-50673252da7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e660916b-4424-4f42-86c7-1cd20ad45545","handle":"qa-50673252da7b","displayName":"QA 50673252da7b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.950324552Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9131a689-9a12-4836-bf94-c15197898f7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9131a689-9a12-4836-bf94-c15197898f7c
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4ec1df375e","displayName":"QA dd4ec1df375e","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9131a689-9a12-4836-bf94-c15197898f7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-dd4ec1df375e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6183d9be-e768-4f31-a751-db0794051b9e","handle":"qa-dd4ec1df375e","displayName":"QA dd4ec1df375e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.021389149Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22b469da-4b08-45a8-915b-bd6e9dad3d72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22b469da-4b08-45a8-915b-bd6e9dad3d72
Content-Type: application/json

--- request body ---
{"handle":"qa-50673252da7b","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-22b469da-4b08-45a8-915b-bd6e9dad3d72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e660916b-4424-4f42-86c7-1cd20ad45545"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0062379e-6a68-4d0c-a46b-f6f56a27de6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0062379e-6a68-4d0c-a46b-f6f56a27de6b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dd4ec1df375e","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0062379e-6a68-4d0c-a46b-f6f56a27de6b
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
Location: /v1/conversations/cnv_7eb85bf9-c5b9-42df-a00f-dec3b431a0fa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7eb85bf9-c5b9-42df-a00f-dec3b431a0fa","subject":"Error contract","status":"open","region":"eu","participants":["qa-50673252da7b","qa-dd4ec1df375e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.100467529Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9f5af9c4-01f9-4c5f-bdb4-02f25eeee79f

--- request headers ---
Accept: application/json
X-Fault-Key: 8f0b79f7-935a-4ad6-b26f-ad239c4715ee
X-Fault: unavailable-once
X-Correlation-Id: qa-9f5af9c4-01f9-4c5f-bdb4-02f25eeee79f
Content-Type: application/json

--- request body ---
{"handle":"qa-dc20e8c2d561","displayName":"QA dc20e8c2d561","password":"****","region":"eu"}

--- response: 503 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f5af9c4-01f9-4c5f-bdb4-02f25eeee79f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-9f5af9c4-01f9-4c5f-bdb4-02f25eeee79f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8bd15c0c-7939-4bc4-b4e8-a6d00e221c12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bd15c0c-7939-4bc4-b4e8-a6d00e221c12
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4ec1df375e","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bd15c0c-7939-4bc4-b4e8-a6d00e221c12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6183d9be-e768-4f31-a751-db0794051b9e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3ed3ce3-17bd-4f68-81ed-de972c349a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3ed3ce3-17bd-4f68-81ed-de972c349a2f
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3ed3ce3-17bd-4f68-81ed-de972c349a2f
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
correlation: qa-a3eb897b-a031-414f-b82b-31df324bd393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3eb897b-a031-414f-b82b-31df324bd393
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4ec1df375e","password":"****"}

--- response: 401 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3eb897b-a031-414f-b82b-31df324bd393
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3eb897b-a031-414f-b82b-31df324bd393"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7491af8-5530-4a66-b4de-955b2ba5858e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7491af8-5530-4a66-b4de-955b2ba5858e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7491af8-5530-4a66-b4de-955b2ba5858e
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9cd65078-b689-46e3-8fda-3028316b4822

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd65078-b689-46e3-8fda-3028316b4822
Content-Type: application/json

--- request body ---
{"handle":"qa-50673252da7b","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd65078-b689-46e3-8fda-3028316b4822
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cd65078-b689-46e3-8fda-3028316b4822"}
```
