# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-4f0e9ecd-0aee-4f9b-bb41-b351f084dab2` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-9195838c-d379-4bc5-b494-4e88ed6cac69` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-68db1b92-e21e-4fc5-8101-c880b00cddeb` |
| 4 | `POST /v1/credits/purchases` | 201 | 42 | `qa-cc5d5c01-4959-40b7-8a60-e374e25f47a3` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-7940199a-6a84-4e01-ba13-c66996e7b9d8` |
| 6 | `POST /v1/credits/purchases` | 201 | 42 | `qa-34ef8cac-1970-4f1d-a37b-fd0205738231` |
| 7 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-0c9e797c-c870-412d-acda-998326f0daaf` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-4e37173c-c520-40c7-a0f9-6e96c7fc442b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a79dcbfd-5586-49b3-950e-5a1153cef53b` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-bb3e91f2-eccf-4168-85be-194fa22baf6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4f0e9ecd-0aee-4f9b-bb41-b351f084dab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f0e9ecd-0aee-4f9b-bb41-b351f084dab2
Content-Type: application/json

--- request body ---
{"handle":"qa-cbd0b2d8b46b","displayName":"QA cbd0b2d8b46b","password":"****","region":"eu"}

--- response: 201 in 448 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f0e9ecd-0aee-4f9b-bb41-b351f084dab2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-cbd0b2d8b46b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd96573e-406c-4cb3-b5dc-0c1ab4443577","handle":"qa-cbd0b2d8b46b","displayName":"QA cbd0b2d8b46b","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.043997638Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9195838c-d379-4bc5-b494-4e88ed6cac69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9195838c-d379-4bc5-b494-4e88ed6cac69
Content-Type: application/json

--- request body ---
{"handle":"qa-655da85ee497","displayName":"QA 655da85ee497","password":"****","region":"us"}

--- response: 201 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9195838c-d379-4bc5-b494-4e88ed6cac69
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
Location: /v1/accounts/qa-655da85ee497
X-Served-Region: us
Content-Length: 181

{"id":"acc_b641d56b-b14f-4df4-9234-8fbbc8970665","handle":"qa-655da85ee497","displayName":"QA 655da85ee497","region":"us","role":"user","createdAt":"2027-01-01T09:55:08.487154373Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-68db1b92-e21e-4fc5-8101-c880b00cddeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68db1b92-e21e-4fc5-8101-c880b00cddeb
Content-Type: application/json

--- request body ---
{"handle":"qa-cbd0b2d8b46b","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-68db1b92-e21e-4fc5-8101-c880b00cddeb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd96573e-406c-4cb3-b5dc-0c1ab4443577"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cc5d5c01-4959-40b7-8a60-e374e25f47a3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-21802e0c0d9047c48e295b5bf63c13ea
X-Correlation-Id: qa-cc5d5c01-4959-40b7-8a60-e374e25f47a3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc5d5c01-4959-40b7-8a60-e374e25f47a3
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
Location: /v1/credits/purchases/pur_500b8783-f50d-44f2-a94f-c3eb04f20d33
Content-Length: 144

{"id":"pur_500b8783-f50d-44f2-a94f-c3eb04f20d33","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.611012965Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7940199a-6a84-4e01-ba13-c66996e7b9d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7940199a-6a84-4e01-ba13-c66996e7b9d8
Content-Type: application/json

--- request body ---
{"handle":"qa-655da85ee497","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7940199a-6a84-4e01-ba13-c66996e7b9d8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b641d56b-b14f-4df4-9234-8fbbc8970665"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-34ef8cac-1970-4f1d-a37b-fd0205738231

--- request headers ---
Accept: application/json
Idempotency-Key: qa-21802e0c0d9047c48e295b5bf63c13ea
X-Correlation-Id: qa-34ef8cac-1970-4f1d-a37b-fd0205738231
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-34ef8cac-1970-4f1d-a37b-fd0205738231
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
Location: /v1/credits/purchases/pur_61203b5d-bb0e-4746-bf85-91fe96dbc9c1
Content-Length: 144

{"id":"pur_61203b5d-bb0e-4746-bf85-91fe96dbc9c1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.719351559Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c9e797c-c870-412d-acda-998326f0daaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c9e797c-c870-412d-acda-998326f0daaf
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c9e797c-c870-412d-acda-998326f0daaf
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-4e37173c-c520-40c7-a0f9-6e96c7fc442b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e37173c-c520-40c7-a0f9-6e96c7fc442b
Content-Type: application/json

--- request body ---
{"handle":"qa-655da85ee497","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e37173c-c520-40c7-a0f9-6e96c7fc442b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e37173c-c520-40c7-a0f9-6e96c7fc442b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a79dcbfd-5586-49b3-950e-5a1153cef53b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a79dcbfd-5586-49b3-950e-5a1153cef53b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a79dcbfd-5586-49b3-950e-5a1153cef53b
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
correlation: qa-bb3e91f2-eccf-4168-85be-194fa22baf6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb3e91f2-eccf-4168-85be-194fa22baf6b
Content-Type: application/json

--- request body ---
{"handle":"qa-cbd0b2d8b46b","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb3e91f2-eccf-4168-85be-194fa22baf6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb3e91f2-eccf-4168-85be-194fa22baf6b"}
```
