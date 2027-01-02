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
| 1 | `POST /v1/accounts` | 201 | 360 | `qa-ba519c5e-ae71-47df-bc5d-613bdc5a0947` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-827bf4e9-2e90-44d7-921a-2075afefa624` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-fb86d249-e2c8-4774-bf5b-b649412fd62b` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-d063d476-5de1-4283-9286-3c1b226e8ec4` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-4b04dc1f-ce0c-438f-8561-a5ae077d3eba` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 39 | `qa-0ce74e8b-b807-4397-883f-c69f4fff84de` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-d7f23e9f-9ab9-45a9-a34b-7847db5c76fd` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-7f13b44b-ef4f-4497-8f7a-4bdc638959cf` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-bcafb7f7-ba98-4c05-ac2e-9491806bfa7e` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-7a08ccee-e217-4054-87e9-b18d5c0b462a` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-e9cd2dd0-4336-4fd9-b330-22317c58edb9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba519c5e-ae71-47df-bc5d-613bdc5a0947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba519c5e-ae71-47df-bc5d-613bdc5a0947
Content-Type: application/json

--- request body ---
{"handle":"qa-eac54c5e565c","displayName":"QA eac54c5e565c","password":"****","region":"eu"}

--- response: 201 in 360 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba519c5e-ae71-47df-bc5d-613bdc5a0947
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
Location: /v1/accounts/qa-eac54c5e565c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82e8923e-969e-46e3-8b83-cfbc93bd3684","handle":"qa-eac54c5e565c","displayName":"QA eac54c5e565c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.892689251Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-827bf4e9-2e90-44d7-921a-2075afefa624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-827bf4e9-2e90-44d7-921a-2075afefa624
Content-Type: application/json

--- request body ---
{"handle":"qa-bd45fbc3402e","displayName":"QA bd45fbc3402e","password":"****","region":"us"}

--- response: 201 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-827bf4e9-2e90-44d7-921a-2075afefa624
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
Location: /v1/accounts/qa-bd45fbc3402e
X-Served-Region: us
Content-Length: 181

{"id":"acc_7357dc08-87fb-4ba0-ad14-021b240ab0f8","handle":"qa-bd45fbc3402e","displayName":"QA bd45fbc3402e","region":"us","role":"user","createdAt":"2026-12-24T08:59:10.221965530Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fb86d249-e2c8-4774-bf5b-b649412fd62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb86d249-e2c8-4774-bf5b-b649412fd62b
Content-Type: application/json

--- request body ---
{"handle":"qa-eac54c5e565c","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb86d249-e2c8-4774-bf5b-b649412fd62b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82e8923e-969e-46e3-8b83-cfbc93bd3684"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d063d476-5de1-4283-9286-3c1b226e8ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d063d476-5de1-4283-9286-3c1b226e8ec4
Content-Type: application/json

--- request body ---
{"handle":"qa-eac54c5e565c","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d063d476-5de1-4283-9286-3c1b226e8ec4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82e8923e-969e-46e3-8b83-cfbc93bd3684"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b04dc1f-ce0c-438f-8561-a5ae077d3eba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b04dc1f-ce0c-438f-8561-a5ae077d3eba
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b04dc1f-ce0c-438f-8561-a5ae077d3eba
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

{"id":"acc_82e8923e-969e-46e3-8b83-cfbc93bd3684","handle":"qa-eac54c5e565c","displayName":"QA eac54c5e565c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.892689251Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-bd45fbc3402e
correlation: qa-0ce74e8b-b807-4397-883f-c69f4fff84de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce74e8b-b807-4397-883f-c69f4fff84de
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ce74e8b-b807-4397-883f-c69f4fff84de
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

{"handle":"qa-bd45fbc3402e","displayName":"QA bd45fbc3402e","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-d7f23e9f-9ab9-45a9-a34b-7847db5c76fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f23e9f-9ab9-45a9-a34b-7847db5c76fd
Content-Type: application/json

--- request body ---
{"handle":"qa-bd45fbc3402e","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7f23e9f-9ab9-45a9-a34b-7847db5c76fd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7357dc08-87fb-4ba0-ad14-021b240ab0f8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f13b44b-ef4f-4497-8f7a-4bdc638959cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f13b44b-ef4f-4497-8f7a-4bdc638959cf
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f13b44b-ef4f-4497-8f7a-4bdc638959cf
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
correlation: qa-bcafb7f7-ba98-4c05-ac2e-9491806bfa7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcafb7f7-ba98-4c05-ac2e-9491806bfa7e
Content-Type: application/json

--- request body ---
{"handle":"qa-bd45fbc3402e","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcafb7f7-ba98-4c05-ac2e-9491806bfa7e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcafb7f7-ba98-4c05-ac2e-9491806bfa7e"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7a08ccee-e217-4054-87e9-b18d5c0b462a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a08ccee-e217-4054-87e9-b18d5c0b462a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7a08ccee-e217-4054-87e9-b18d5c0b462a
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
correlation: qa-e9cd2dd0-4336-4fd9-b330-22317c58edb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9cd2dd0-4336-4fd9-b330-22317c58edb9
Content-Type: application/json

--- request body ---
{"handle":"qa-eac54c5e565c","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9cd2dd0-4336-4fd9-b330-22317c58edb9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e9cd2dd0-4336-4fd9-b330-22317c58edb9"}
```
