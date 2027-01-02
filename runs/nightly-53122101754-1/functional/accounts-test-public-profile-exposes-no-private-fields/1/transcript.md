# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 366 | `qa-399b95ca-6557-4841-af2d-410a403da7f4` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-e33bf3e1-7a7f-428d-993d-4a34b67571bb` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-89f0d68c-def2-435a-abf3-7daa82ec0b61` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 34 | `qa-d0daddc8-1426-43e0-baab-e590b70deb32` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 17 | `qa-dcce5a15-d000-4d39-8bde-44e433a9fbf7` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-31fdc9e6-89c1-494c-b2ff-f75273564f58` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-05a638fe-d97e-4b5d-8f5e-ad69ae828c48` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2826f250-5357-44de-9ed8-06e7b3f3a4b5` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-20773bb7-f744-432f-86e5-e3a84adcbc20` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6389c3de-b5aa-4897-b623-2f5324d3a31b` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-4ed81886-5585-4706-9d59-c39fea5e6fcf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-399b95ca-6557-4841-af2d-410a403da7f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-399b95ca-6557-4841-af2d-410a403da7f4
Content-Type: application/json

--- request body ---
{"handle":"qa-8ce0e68b616e","displayName":"QA 8ce0e68b616e","password":"****","region":"eu"}

--- response: 201 in 366 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-399b95ca-6557-4841-af2d-410a403da7f4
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
Location: /v1/accounts/qa-8ce0e68b616e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2b63c19a-e9b3-483e-bbef-03a8d8f7efe6","handle":"qa-8ce0e68b616e","displayName":"QA 8ce0e68b616e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.099244520Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e33bf3e1-7a7f-428d-993d-4a34b67571bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e33bf3e1-7a7f-428d-993d-4a34b67571bb
Content-Type: application/json

--- request body ---
{"handle":"qa-4acefd2f003f","displayName":"QA 4acefd2f003f","password":"****","region":"us"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e33bf3e1-7a7f-428d-993d-4a34b67571bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-4acefd2f003f
X-Served-Region: us
Content-Length: 181

{"id":"acc_45cce174-323c-47cc-8d0c-a3427200f767","handle":"qa-4acefd2f003f","displayName":"QA 4acefd2f003f","region":"us","role":"user","createdAt":"2027-01-01T09:55:13.475467360Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-89f0d68c-def2-435a-abf3-7daa82ec0b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89f0d68c-def2-435a-abf3-7daa82ec0b61
Content-Type: application/json

--- request body ---
{"handle":"qa-8ce0e68b616e","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-89f0d68c-def2-435a-abf3-7daa82ec0b61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2b63c19a-e9b3-483e-bbef-03a8d8f7efe6"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-4acefd2f003f
correlation: qa-d0daddc8-1426-43e0-baab-e590b70deb32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0daddc8-1426-43e0-baab-e590b70deb32
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0daddc8-1426-43e0-baab-e590b70deb32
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
Content-Length: 74

{"handle":"qa-4acefd2f003f","displayName":"QA 4acefd2f003f","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-4acefd2f003f
correlation: qa-dcce5a15-d000-4d39-8bde-44e433a9fbf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcce5a15-d000-4d39-8bde-44e433a9fbf7
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcce5a15-d000-4d39-8bde-44e433a9fbf7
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
Content-Length: 74

{"handle":"qa-4acefd2f003f","displayName":"QA 4acefd2f003f","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-4acefd2f003f
correlation: qa-31fdc9e6-89c1-494c-b2ff-f75273564f58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31fdc9e6-89c1-494c-b2ff-f75273564f58
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-31fdc9e6-89c1-494c-b2ff-f75273564f58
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
Content-Length: 74

{"handle":"qa-4acefd2f003f","displayName":"QA 4acefd2f003f","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-05a638fe-d97e-4b5d-8f5e-ad69ae828c48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05a638fe-d97e-4b5d-8f5e-ad69ae828c48
Content-Type: application/json

--- request body ---
{"handle":"qa-4acefd2f003f","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-05a638fe-d97e-4b5d-8f5e-ad69ae828c48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45cce174-323c-47cc-8d0c-a3427200f767"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2826f250-5357-44de-9ed8-06e7b3f3a4b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2826f250-5357-44de-9ed8-06e7b3f3a4b5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2826f250-5357-44de-9ed8-06e7b3f3a4b5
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-20773bb7-f744-432f-86e5-e3a84adcbc20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20773bb7-f744-432f-86e5-e3a84adcbc20
Content-Type: application/json

--- request body ---
{"handle":"qa-4acefd2f003f","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20773bb7-f744-432f-86e5-e3a84adcbc20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20773bb7-f744-432f-86e5-e3a84adcbc20"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6389c3de-b5aa-4897-b623-2f5324d3a31b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6389c3de-b5aa-4897-b623-2f5324d3a31b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6389c3de-b5aa-4897-b623-2f5324d3a31b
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
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-4ed81886-5585-4706-9d59-c39fea5e6fcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed81886-5585-4706-9d59-c39fea5e6fcf
Content-Type: application/json

--- request body ---
{"handle":"qa-8ce0e68b616e","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ed81886-5585-4706-9d59-c39fea5e6fcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4ed81886-5585-4706-9d59-c39fea5e6fcf"}
```
