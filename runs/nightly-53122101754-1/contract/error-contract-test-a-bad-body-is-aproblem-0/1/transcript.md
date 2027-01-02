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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-aff01e87-bf53-478a-a8ae-6df152addb96` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-8a016235-b4b5-4ed0-9423-c8a59cc1741a` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-4fed1c16-44b9-46f2-8a76-25da306dbd19` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-4ed0a63d-0506-4a2d-b01a-af1a33eef1d3` |
| 5 | `POST /v1/auth/token` | 400 | 20 | `qa-443c0b06-8dc0-4005-95d1-c2a74b8b585a` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-5e2ad71d-554d-4f0a-8525-7240125d6c77` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-650de8e8-1d52-4544-a328-df7ac6f8d4e4` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-1c7f2e67-8ca7-4de0-b06d-033028ce6c87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-2162eef3-dc9c-41fc-a193-06aeb7f7c587` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-8445db70-05e3-49b1-b84b-ebdd34cf75ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aff01e87-bf53-478a-a8ae-6df152addb96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff01e87-bf53-478a-a8ae-6df152addb96
Content-Type: application/json

--- request body ---
{"handle":"qa-5b750c18e581","displayName":"QA 5b750c18e581","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-aff01e87-bf53-478a-a8ae-6df152addb96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-5b750c18e581
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0ed816e9-fd2f-49af-b116-f59a68b1d133","handle":"qa-5b750c18e581","displayName":"QA 5b750c18e581","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.325182835Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8a016235-b4b5-4ed0-9423-c8a59cc1741a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a016235-b4b5-4ed0-9423-c8a59cc1741a
Content-Type: application/json

--- request body ---
{"handle":"qa-f921bfe806a1","displayName":"QA f921bfe806a1","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a016235-b4b5-4ed0-9423-c8a59cc1741a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-f921bfe806a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4afc098-d6e3-48b1-be30-69ceda0f2036","handle":"qa-f921bfe806a1","displayName":"QA f921bfe806a1","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.393442603Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4fed1c16-44b9-46f2-8a76-25da306dbd19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fed1c16-44b9-46f2-8a76-25da306dbd19
Content-Type: application/json

--- request body ---
{"handle":"qa-5b750c18e581","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fed1c16-44b9-46f2-8a76-25da306dbd19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ed816e9-fd2f-49af-b116-f59a68b1d133"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4ed0a63d-0506-4a2d-b01a-af1a33eef1d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed0a63d-0506-4a2d-b01a-af1a33eef1d3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f921bfe806a1","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ed0a63d-0506-4a2d-b01a-af1a33eef1d3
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
Location: /v1/conversations/cnv_12b05332-cc30-4097-914f-191361a12306
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_12b05332-cc30-4097-914f-191361a12306","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b750c18e581","qa-f921bfe806a1"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.507558675Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-443c0b06-8dc0-4005-95d1-c2a74b8b585a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-443c0b06-8dc0-4005-95d1-c2a74b8b585a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-443c0b06-8dc0-4005-95d1-c2a74b8b585a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-443c0b06-8dc0-4005-95d1-c2a74b8b585a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e2ad71d-554d-4f0a-8525-7240125d6c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e2ad71d-554d-4f0a-8525-7240125d6c77
Content-Type: application/json

--- request body ---
{"handle":"qa-f921bfe806a1","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e2ad71d-554d-4f0a-8525-7240125d6c77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4afc098-d6e3-48b1-be30-69ceda0f2036"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-650de8e8-1d52-4544-a328-df7ac6f8d4e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-650de8e8-1d52-4544-a328-df7ac6f8d4e4
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-650de8e8-1d52-4544-a328-df7ac6f8d4e4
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
correlation: qa-1c7f2e67-8ca7-4de0-b06d-033028ce6c87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c7f2e67-8ca7-4de0-b06d-033028ce6c87
Content-Type: application/json

--- request body ---
{"handle":"qa-f921bfe806a1","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c7f2e67-8ca7-4de0-b06d-033028ce6c87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c7f2e67-8ca7-4de0-b06d-033028ce6c87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2162eef3-dc9c-41fc-a193-06aeb7f7c587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2162eef3-dc9c-41fc-a193-06aeb7f7c587
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2162eef3-dc9c-41fc-a193-06aeb7f7c587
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
correlation: qa-8445db70-05e3-49b1-b84b-ebdd34cf75ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8445db70-05e3-49b1-b84b-ebdd34cf75ed
Content-Type: application/json

--- request body ---
{"handle":"qa-5b750c18e581","password":"****"}

--- response: 401 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8445db70-05e3-49b1-b84b-ebdd34cf75ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8445db70-05e3-49b1-b84b-ebdd34cf75ed"}
```
