# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-ebd9544e-b323-4044-8ddf-592ad0bcac1b` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-642adf13-1b0b-4de1-8d9e-6439f436e818` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-885d109f-0c08-4dac-ac33-abda9b4534b1` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-d188d592-75ef-4e23-af96-c83f9ae2f26b` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 19 | `qa-d0b52107-27e2-492b-bd7c-e741eba08b89` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-8e7ec6f5-fb81-44b0-9fdc-4819cb900c0a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-cbbb7c16-7433-42ae-ac53-660f61a209ea` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-2b63fa0c-7605-42d0-a794-04bec2c901b1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-2eca2c8f-1337-4bcf-be5f-56325e282172` |
| 10 | `POST /v1/auth/token` | 401 | 2 | `qa-761c4bcb-7205-4e00-9f63-c4da7677d725` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ebd9544e-b323-4044-8ddf-592ad0bcac1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebd9544e-b323-4044-8ddf-592ad0bcac1b
Content-Type: application/json

--- request body ---
{"handle":"qa-5329826c47ae","displayName":"QA 5329826c47ae","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebd9544e-b323-4044-8ddf-592ad0bcac1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Location: /v1/accounts/qa-5329826c47ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85e815e3-71b0-4bff-9fd6-c5fb4faa94f0","handle":"qa-5329826c47ae","displayName":"QA 5329826c47ae","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.647293781Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-642adf13-1b0b-4de1-8d9e-6439f436e818

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642adf13-1b0b-4de1-8d9e-6439f436e818
Content-Type: application/json

--- request body ---
{"handle":"qa-97242387919f","displayName":"QA 97242387919f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-642adf13-1b0b-4de1-8d9e-6439f436e818
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Location: /v1/accounts/qa-97242387919f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_026813eb-af42-477e-b158-0a06fa53dd80","handle":"qa-97242387919f","displayName":"QA 97242387919f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.691343138Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-885d109f-0c08-4dac-ac33-abda9b4534b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-885d109f-0c08-4dac-ac33-abda9b4534b1
Content-Type: application/json

--- request body ---
{"handle":"qa-5329826c47ae","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-885d109f-0c08-4dac-ac33-abda9b4534b1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85e815e3-71b0-4bff-9fd6-c5fb4faa94f0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d188d592-75ef-4e23-af96-c83f9ae2f26b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d188d592-75ef-4e23-af96-c83f9ae2f26b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-97242387919f","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d188d592-75ef-4e23-af96-c83f9ae2f26b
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
Location: /v1/conversations/cnv_2558bea5-6e60-40a2-986b-731ffceb136c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2558bea5-6e60-40a2-986b-731ffceb136c","subject":"Error contract","status":"open","region":"eu","participants":["qa-5329826c47ae","qa-97242387919f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.774932085Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-5329826c47ae
correlation: qa-d0b52107-27e2-492b-bd7c-e741eba08b89

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9e10a29d-4420-4352-b46f-43f5de067529
X-Correlation-Id: qa-d0b52107-27e2-492b-bd7c-e741eba08b89
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0b52107-27e2-492b-bd7c-e741eba08b89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-5329826c47ae","correlationId":"qa-d0b52107-27e2-492b-bd7c-e741eba08b89"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8e7ec6f5-fb81-44b0-9fdc-4819cb900c0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7ec6f5-fb81-44b0-9fdc-4819cb900c0a
Content-Type: application/json

--- request body ---
{"handle":"qa-97242387919f","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e7ec6f5-fb81-44b0-9fdc-4819cb900c0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_026813eb-af42-477e-b158-0a06fa53dd80"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbbb7c16-7433-42ae-ac53-660f61a209ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbbb7c16-7433-42ae-ac53-660f61a209ea
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbbb7c16-7433-42ae-ac53-660f61a209ea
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
correlation: qa-2b63fa0c-7605-42d0-a794-04bec2c901b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b63fa0c-7605-42d0-a794-04bec2c901b1
Content-Type: application/json

--- request body ---
{"handle":"qa-97242387919f","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b63fa0c-7605-42d0-a794-04bec2c901b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2b63fa0c-7605-42d0-a794-04bec2c901b1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2eca2c8f-1337-4bcf-be5f-56325e282172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eca2c8f-1337-4bcf-be5f-56325e282172
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2eca2c8f-1337-4bcf-be5f-56325e282172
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
correlation: qa-761c4bcb-7205-4e00-9f63-c4da7677d725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761c4bcb-7205-4e00-9f63-c4da7677d725
Content-Type: application/json

--- request body ---
{"handle":"qa-5329826c47ae","password":"****"}

--- response: 401 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-761c4bcb-7205-4e00-9f63-c4da7677d725
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-761c4bcb-7205-4e00-9f63-c4da7677d725"}
```
