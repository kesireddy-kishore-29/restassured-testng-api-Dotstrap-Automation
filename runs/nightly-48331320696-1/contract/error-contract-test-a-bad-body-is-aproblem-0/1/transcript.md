# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-8e571ba9-eedc-44a7-afb4-678d01aeecb2` |
| 2 | `POST /v1/accounts` | 201 | 86 | `qa-94a92a89-ff0d-49a6-9e41-401707888338` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-35195a86-0cec-433e-ae2f-6cae00902bff` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-c5d35ebe-be04-4e58-b677-958815c6ee1d` |
| 5 | `POST /v1/auth/token` | 400 | 20 | `qa-c742ceef-8376-44ae-825a-b9b54c0ba86f` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-681e333f-6811-4403-93f9-68d86a74c522` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-74edc7ca-7191-4527-a14a-3c255861e840` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-60d0fd8f-d217-4ad6-a918-7126c105d2b7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-c7373d22-7ddf-40d5-9e42-78d6c2dbef81` |
| 10 | `POST /v1/auth/token` | 401 | 44 | `qa-dfa5e113-cde8-4655-ab53-3c51aaf5043b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8e571ba9-eedc-44a7-afb4-678d01aeecb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e571ba9-eedc-44a7-afb4-678d01aeecb2
Content-Type: application/json

--- request body ---
{"handle":"qa-e1bbe0013178","displayName":"QA e1bbe0013178","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e571ba9-eedc-44a7-afb4-678d01aeecb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-e1bbe0013178
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89eb45c8-93e2-45a7-92aa-3b80ee4516d0","handle":"qa-e1bbe0013178","displayName":"QA e1bbe0013178","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.860073710Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-94a92a89-ff0d-49a6-9e41-401707888338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94a92a89-ff0d-49a6-9e41-401707888338
Content-Type: application/json

--- request body ---
{"handle":"qa-92a58e999ef5","displayName":"QA 92a58e999ef5","password":"****","region":"eu"}

--- response: 201 in 86 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-94a92a89-ff0d-49a6-9e41-401707888338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-92a58e999ef5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28c7561c-02ef-49c2-9130-f111eaba15f2","handle":"qa-92a58e999ef5","displayName":"QA 92a58e999ef5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.943439273Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-35195a86-0cec-433e-ae2f-6cae00902bff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35195a86-0cec-433e-ae2f-6cae00902bff
Content-Type: application/json

--- request body ---
{"handle":"qa-e1bbe0013178","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-35195a86-0cec-433e-ae2f-6cae00902bff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89eb45c8-93e2-45a7-92aa-3b80ee4516d0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c5d35ebe-be04-4e58-b677-958815c6ee1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5d35ebe-be04-4e58-b677-958815c6ee1d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-92a58e999ef5","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5d35ebe-be04-4e58-b677-958815c6ee1d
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
Location: /v1/conversations/cnv_0aa44ce0-4da2-4f21-b218-ce21a3f50110
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0aa44ce0-4da2-4f21-b218-ce21a3f50110","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1bbe0013178","qa-92a58e999ef5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.034458687Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c742ceef-8376-44ae-825a-b9b54c0ba86f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c742ceef-8376-44ae-825a-b9b54c0ba86f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c742ceef-8376-44ae-825a-b9b54c0ba86f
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
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-c742ceef-8376-44ae-825a-b9b54c0ba86f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-681e333f-6811-4403-93f9-68d86a74c522

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-681e333f-6811-4403-93f9-68d86a74c522
Content-Type: application/json

--- request body ---
{"handle":"qa-92a58e999ef5","password":"****"}

--- response: 200 in 48 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-681e333f-6811-4403-93f9-68d86a74c522
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28c7561c-02ef-49c2-9130-f111eaba15f2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-74edc7ca-7191-4527-a14a-3c255861e840

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74edc7ca-7191-4527-a14a-3c255861e840
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-74edc7ca-7191-4527-a14a-3c255861e840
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
correlation: qa-60d0fd8f-d217-4ad6-a918-7126c105d2b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60d0fd8f-d217-4ad6-a918-7126c105d2b7
Content-Type: application/json

--- request body ---
{"handle":"qa-92a58e999ef5","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60d0fd8f-d217-4ad6-a918-7126c105d2b7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60d0fd8f-d217-4ad6-a918-7126c105d2b7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7373d22-7ddf-40d5-9e42-78d6c2dbef81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7373d22-7ddf-40d5-9e42-78d6c2dbef81
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7373d22-7ddf-40d5-9e42-78d6c2dbef81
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
correlation: qa-dfa5e113-cde8-4655-ab53-3c51aaf5043b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa5e113-cde8-4655-ab53-3c51aaf5043b
Content-Type: application/json

--- request body ---
{"handle":"qa-e1bbe0013178","password":"****"}

--- response: 401 in 44 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfa5e113-cde8-4655-ab53-3c51aaf5043b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfa5e113-cde8-4655-ab53-3c51aaf5043b"}
```
