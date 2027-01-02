# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-3fbae0f7-c750-4bcf-be5b-0a32afd82d72` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-68cdd8ab-27cb-48fe-8ff8-ec814eaf512d` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-fc5eedc3-3aff-47a7-be17-99704cee920b` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-4792ac7d-220c-4679-85b8-f78a8cdbfdcc` |
| 5 | `POST /v1/accounts` | 415 | 26 | `qa-c8017c96-c60e-4324-bd61-a7427592b97f` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-2936267e-5508-4a9f-ac0a-8e7f99277bdc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-eefe6109-c344-4f07-aaba-0b1ff6fb3d2a` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-69c9e8a3-cd60-4a79-a141-55bb2ea0bcc0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a0b9297e-3b37-47e9-ba69-7265caba74f2` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-becc00b5-abb2-4fd3-8a7d-52206dc3ed56` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3fbae0f7-c750-4bcf-be5b-0a32afd82d72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fbae0f7-c750-4bcf-be5b-0a32afd82d72
Content-Type: application/json

--- request body ---
{"handle":"qa-06c43cb1f293","displayName":"QA 06c43cb1f293","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fbae0f7-c750-4bcf-be5b-0a32afd82d72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 9
Location: /v1/accounts/qa-06c43cb1f293
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7e77a4e-7610-4dca-9a69-e7aaba85c6ad","handle":"qa-06c43cb1f293","displayName":"QA 06c43cb1f293","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.699682062Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-68cdd8ab-27cb-48fe-8ff8-ec814eaf512d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cdd8ab-27cb-48fe-8ff8-ec814eaf512d
Content-Type: application/json

--- request body ---
{"handle":"qa-397b2d5c6e6e","displayName":"QA 397b2d5c6e6e","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-68cdd8ab-27cb-48fe-8ff8-ec814eaf512d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 9
Location: /v1/accounts/qa-397b2d5c6e6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d822fb80-13ec-4be1-b463-793cbbca6f03","handle":"qa-397b2d5c6e6e","displayName":"QA 397b2d5c6e6e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.771347042Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fc5eedc3-3aff-47a7-be17-99704cee920b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc5eedc3-3aff-47a7-be17-99704cee920b
Content-Type: application/json

--- request body ---
{"handle":"qa-06c43cb1f293","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc5eedc3-3aff-47a7-be17-99704cee920b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7e77a4e-7610-4dca-9a69-e7aaba85c6ad"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4792ac7d-220c-4679-85b8-f78a8cdbfdcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4792ac7d-220c-4679-85b8-f78a8cdbfdcc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-397b2d5c6e6e","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4792ac7d-220c-4679-85b8-f78a8cdbfdcc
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
Location: /v1/conversations/cnv_8185685c-32b8-4adb-a9c5-19cacc006b58
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8185685c-32b8-4adb-a9c5-19cacc006b58","subject":"Error contract","status":"open","region":"eu","participants":["qa-06c43cb1f293","qa-397b2d5c6e6e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.885822742Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-c8017c96-c60e-4324-bd61-a7427592b97f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8017c96-c60e-4324-bd61-a7427592b97f
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8017c96-c60e-4324-bd61-a7427592b97f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-c8017c96-c60e-4324-bd61-a7427592b97f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2936267e-5508-4a9f-ac0a-8e7f99277bdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2936267e-5508-4a9f-ac0a-8e7f99277bdc
Content-Type: application/json

--- request body ---
{"handle":"qa-397b2d5c6e6e","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2936267e-5508-4a9f-ac0a-8e7f99277bdc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d822fb80-13ec-4be1-b463-793cbbca6f03"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eefe6109-c344-4f07-aaba-0b1ff6fb3d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eefe6109-c344-4f07-aaba-0b1ff6fb3d2a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eefe6109-c344-4f07-aaba-0b1ff6fb3d2a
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
correlation: qa-69c9e8a3-cd60-4a79-a141-55bb2ea0bcc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c9e8a3-cd60-4a79-a141-55bb2ea0bcc0
Content-Type: application/json

--- request body ---
{"handle":"qa-397b2d5c6e6e","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c9e8a3-cd60-4a79-a141-55bb2ea0bcc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69c9e8a3-cd60-4a79-a141-55bb2ea0bcc0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0b9297e-3b37-47e9-ba69-7265caba74f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0b9297e-3b37-47e9-ba69-7265caba74f2
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0b9297e-3b37-47e9-ba69-7265caba74f2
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
correlation: qa-becc00b5-abb2-4fd3-8a7d-52206dc3ed56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-becc00b5-abb2-4fd3-8a7d-52206dc3ed56
Content-Type: application/json

--- request body ---
{"handle":"qa-06c43cb1f293","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-becc00b5-abb2-4fd3-8a7d-52206dc3ed56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-becc00b5-abb2-4fd3-8a7d-52206dc3ed56"}
```
