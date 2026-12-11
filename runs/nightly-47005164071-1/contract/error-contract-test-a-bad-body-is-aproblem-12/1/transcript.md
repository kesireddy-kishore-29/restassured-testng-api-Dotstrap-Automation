# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-929010f5-635d-4a3c-9f5d-d35d2867897b` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-64a88a42-155a-4874-a86c-eb62b10cfa2c` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-0407b0d3-0a45-4cbc-a9b5-0d050bca3ead` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-0424532f-db74-4df4-843b-b0df4ebe24fd` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 15 | `qa-af61151f-7818-433a-9c69-4baa84c39e57` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-39289b7d-556a-435e-8417-2ef5a9269860` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-25f9c2c4-8951-4c23-be9e-dfa1fb0b96a4` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-9ba5cf24-9bb7-4728-8370-47e0c250555c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-33e41ec3-1923-4693-977e-e88d00ed94e2` |
| 10 | `POST /v1/auth/token` | 401 | 43 | `qa-15d052ab-e310-4916-8fc6-95068bb1df2d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-929010f5-635d-4a3c-9f5d-d35d2867897b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-929010f5-635d-4a3c-9f5d-d35d2867897b
Content-Type: application/json

--- request body ---
{"handle":"qa-9748f4ad0046","displayName":"QA 9748f4ad0046","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-929010f5-635d-4a3c-9f5d-d35d2867897b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Location: /v1/accounts/qa-9748f4ad0046
X-Served-Region: eu
Content-Length: 181

{"id":"acc_840d80ec-e03d-464c-ac87-dcd259403143","handle":"qa-9748f4ad0046","displayName":"QA 9748f4ad0046","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.760881347Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-64a88a42-155a-4874-a86c-eb62b10cfa2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a88a42-155a-4874-a86c-eb62b10cfa2c
Content-Type: application/json

--- request body ---
{"handle":"qa-2574371bbe01","displayName":"QA 2574371bbe01","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a88a42-155a-4874-a86c-eb62b10cfa2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Location: /v1/accounts/qa-2574371bbe01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6097307a-4b2c-4fd0-8cac-c57ddd157df2","handle":"qa-2574371bbe01","displayName":"QA 2574371bbe01","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.807155615Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0407b0d3-0a45-4cbc-a9b5-0d050bca3ead

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0407b0d3-0a45-4cbc-a9b5-0d050bca3ead
Content-Type: application/json

--- request body ---
{"handle":"qa-9748f4ad0046","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0407b0d3-0a45-4cbc-a9b5-0d050bca3ead
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_840d80ec-e03d-464c-ac87-dcd259403143"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0424532f-db74-4df4-843b-b0df4ebe24fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0424532f-db74-4df4-843b-b0df4ebe24fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2574371bbe01","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0424532f-db74-4df4-843b-b0df4ebe24fd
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
Location: /v1/conversations/cnv_18651b68-cf5f-4864-b40c-a91e82abe5cd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_18651b68-cf5f-4864-b40c-a91e82abe5cd","subject":"Error contract","status":"open","region":"eu","participants":["qa-9748f4ad0046","qa-2574371bbe01"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.869335293Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_18651b68-cf5f-4864-b40c-a91e82abe5cd/messages
correlation: qa-af61151f-7818-433a-9c69-4baa84c39e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af61151f-7818-433a-9c69-4baa84c39e57
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af61151f-7818-433a-9c69-4baa84c39e57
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_18651b68-cf5f-4864-b40c-a91e82abe5cd/messages","correlationId":"qa-af61151f-7818-433a-9c69-4baa84c39e57"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-39289b7d-556a-435e-8417-2ef5a9269860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39289b7d-556a-435e-8417-2ef5a9269860
Content-Type: application/json

--- request body ---
{"handle":"qa-2574371bbe01","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-39289b7d-556a-435e-8417-2ef5a9269860
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6097307a-4b2c-4fd0-8cac-c57ddd157df2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25f9c2c4-8951-4c23-be9e-dfa1fb0b96a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25f9c2c4-8951-4c23-be9e-dfa1fb0b96a4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25f9c2c4-8951-4c23-be9e-dfa1fb0b96a4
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
correlation: qa-9ba5cf24-9bb7-4728-8370-47e0c250555c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ba5cf24-9bb7-4728-8370-47e0c250555c
Content-Type: application/json

--- request body ---
{"handle":"qa-2574371bbe01","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ba5cf24-9bb7-4728-8370-47e0c250555c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ba5cf24-9bb7-4728-8370-47e0c250555c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33e41ec3-1923-4693-977e-e88d00ed94e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e41ec3-1923-4693-977e-e88d00ed94e2
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33e41ec3-1923-4693-977e-e88d00ed94e2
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-15d052ab-e310-4916-8fc6-95068bb1df2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d052ab-e310-4916-8fc6-95068bb1df2d
Content-Type: application/json

--- request body ---
{"handle":"qa-9748f4ad0046","password":"****"}

--- response: 401 in 43 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15d052ab-e310-4916-8fc6-95068bb1df2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15d052ab-e310-4916-8fc6-95068bb1df2d"}
```
