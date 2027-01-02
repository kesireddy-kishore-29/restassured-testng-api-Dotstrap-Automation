# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 374 | `qa-f4788e90-a6d7-48cf-8a7a-abdd1ce38bc7` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-5f266ecb-93c3-45db-bde2-e4ed07a62250` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-109c800f-8aea-4530-83c7-d84b795558ef` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-5125cbfe-2573-4fd4-8944-30fa21904a10` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-472521d2-5149-4923-b010-05cd0b2842d4` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 38 | `qa-9fe8ed7d-6963-443d-ba7e-e4781ff1385e` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-9a8f7529-65a2-428b-8f13-a6836b50e5e0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ee32b2ea-1116-4a35-885a-93dac7e36940` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-b0584f9a-c6d5-4662-91ad-678402da116a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d5ae9242-4154-4dfc-a43e-cd57194cd8f5` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-89fa1aaf-fc84-4857-91df-fecd331406aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f4788e90-a6d7-48cf-8a7a-abdd1ce38bc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4788e90-a6d7-48cf-8a7a-abdd1ce38bc7
Content-Type: application/json

--- request body ---
{"handle":"qa-89861271ce90","displayName":"QA 89861271ce90","password":"****","region":"eu"}

--- response: 201 in 374 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4788e90-a6d7-48cf-8a7a-abdd1ce38bc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-89861271ce90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fa1ef5d-b59a-4401-8512-e4686db33378","handle":"qa-89861271ce90","displayName":"QA 89861271ce90","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.217108010Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5f266ecb-93c3-45db-bde2-e4ed07a62250

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f266ecb-93c3-45db-bde2-e4ed07a62250
Content-Type: application/json

--- request body ---
{"handle":"qa-e60c823200aa","displayName":"QA e60c823200aa","password":"****","region":"us"}

--- response: 201 in 33 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f266ecb-93c3-45db-bde2-e4ed07a62250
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
Location: /v1/accounts/qa-e60c823200aa
X-Served-Region: us
Content-Length: 181

{"id":"acc_cada8c01-9bee-4c3d-946e-43b4101d78f4","handle":"qa-e60c823200aa","displayName":"QA e60c823200aa","region":"us","role":"user","createdAt":"2027-01-02T09:19:37.538391912Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-109c800f-8aea-4530-83c7-d84b795558ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-109c800f-8aea-4530-83c7-d84b795558ef
Content-Type: application/json

--- request body ---
{"handle":"qa-89861271ce90","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-109c800f-8aea-4530-83c7-d84b795558ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fa1ef5d-b59a-4401-8512-e4686db33378"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5125cbfe-2573-4fd4-8944-30fa21904a10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5125cbfe-2573-4fd4-8944-30fa21904a10
Content-Type: application/json

--- request body ---
{"handle":"qa-89861271ce90","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5125cbfe-2573-4fd4-8944-30fa21904a10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fa1ef5d-b59a-4401-8512-e4686db33378"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-472521d2-5149-4923-b010-05cd0b2842d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472521d2-5149-4923-b010-05cd0b2842d4
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-472521d2-5149-4923-b010-05cd0b2842d4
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

{"id":"acc_8fa1ef5d-b59a-4401-8512-e4686db33378","handle":"qa-89861271ce90","displayName":"QA 89861271ce90","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.217108010Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-e60c823200aa
correlation: qa-9fe8ed7d-6963-443d-ba7e-e4781ff1385e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fe8ed7d-6963-443d-ba7e-e4781ff1385e
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fe8ed7d-6963-443d-ba7e-e4781ff1385e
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

{"handle":"qa-e60c823200aa","displayName":"QA e60c823200aa","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-9a8f7529-65a2-428b-8f13-a6836b50e5e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a8f7529-65a2-428b-8f13-a6836b50e5e0
Content-Type: application/json

--- request body ---
{"handle":"qa-e60c823200aa","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a8f7529-65a2-428b-8f13-a6836b50e5e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cada8c01-9bee-4c3d-946e-43b4101d78f4"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee32b2ea-1116-4a35-885a-93dac7e36940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee32b2ea-1116-4a35-885a-93dac7e36940
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee32b2ea-1116-4a35-885a-93dac7e36940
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
correlation: qa-b0584f9a-c6d5-4662-91ad-678402da116a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0584f9a-c6d5-4662-91ad-678402da116a
Content-Type: application/json

--- request body ---
{"handle":"qa-e60c823200aa","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0584f9a-c6d5-4662-91ad-678402da116a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0584f9a-c6d5-4662-91ad-678402da116a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5ae9242-4154-4dfc-a43e-cd57194cd8f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5ae9242-4154-4dfc-a43e-cd57194cd8f5
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5ae9242-4154-4dfc-a43e-cd57194cd8f5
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-89fa1aaf-fc84-4857-91df-fecd331406aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fa1aaf-fc84-4857-91df-fecd331406aa
Content-Type: application/json

--- request body ---
{"handle":"qa-89861271ce90","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89fa1aaf-fc84-4857-91df-fecd331406aa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89fa1aaf-fc84-4857-91df-fecd331406aa"}
```
