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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-5a8326b5-eb4d-4671-b071-d03b018b3301` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-0905941b-398b-42d2-9391-2ff2434b45a8` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-4ce4012a-9517-40aa-89e1-a1e614c13823` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-517de296-21f1-439a-89fc-e9fe9fd4fd60` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 23 | `qa-74029a50-d170-4379-ac07-d98c54259105` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-61515af4-65d7-43f6-beec-a4f400f2ec06` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-e398f8d9-e08e-4823-bdb1-c3b2544a02e9` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-d53d16ad-8b98-4439-9a3e-826154316633` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-394c76c3-38de-4e00-aa2d-11ac4933e16f` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-74944a51-6241-4726-95a9-4ad2e6804aec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5a8326b5-eb4d-4671-b071-d03b018b3301

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a8326b5-eb4d-4671-b071-d03b018b3301
Content-Type: application/json

--- request body ---
{"handle":"qa-0d3a3be635e2","displayName":"QA 0d3a3be635e2","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a8326b5-eb4d-4671-b071-d03b018b3301
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Location: /v1/accounts/qa-0d3a3be635e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40b8b4d8-e2ec-4a55-b02d-d63b651856d6","handle":"qa-0d3a3be635e2","displayName":"QA 0d3a3be635e2","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.247702478Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0905941b-398b-42d2-9391-2ff2434b45a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0905941b-398b-42d2-9391-2ff2434b45a8
Content-Type: application/json

--- request body ---
{"handle":"qa-c1dce1cea43b","displayName":"QA c1dce1cea43b","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0905941b-398b-42d2-9391-2ff2434b45a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Location: /v1/accounts/qa-c1dce1cea43b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f6f44c38-0f6a-45af-9b3a-51ba5728183e","handle":"qa-c1dce1cea43b","displayName":"QA c1dce1cea43b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.289248382Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4ce4012a-9517-40aa-89e1-a1e614c13823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce4012a-9517-40aa-89e1-a1e614c13823
Content-Type: application/json

--- request body ---
{"handle":"qa-0d3a3be635e2","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ce4012a-9517-40aa-89e1-a1e614c13823
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40b8b4d8-e2ec-4a55-b02d-d63b651856d6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-517de296-21f1-439a-89fc-e9fe9fd4fd60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-517de296-21f1-439a-89fc-e9fe9fd4fd60
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c1dce1cea43b","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-517de296-21f1-439a-89fc-e9fe9fd4fd60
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
Location: /v1/conversations/cnv_1d7878ae-562e-426b-98fc-c923cb064b16
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1d7878ae-562e-426b-98fc-c923cb064b16","subject":"Error contract","status":"open","region":"eu","participants":["qa-0d3a3be635e2","qa-c1dce1cea43b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.366024120Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1d7878ae-562e-426b-98fc-c923cb064b16/messages
correlation: qa-74029a50-d170-4379-ac07-d98c54259105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74029a50-d170-4379-ac07-d98c54259105
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74029a50-d170-4379-ac07-d98c54259105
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_1d7878ae-562e-426b-98fc-c923cb064b16/messages","correlationId":"qa-74029a50-d170-4379-ac07-d98c54259105"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-61515af4-65d7-43f6-beec-a4f400f2ec06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61515af4-65d7-43f6-beec-a4f400f2ec06
Content-Type: application/json

--- request body ---
{"handle":"qa-c1dce1cea43b","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-61515af4-65d7-43f6-beec-a4f400f2ec06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f6f44c38-0f6a-45af-9b3a-51ba5728183e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e398f8d9-e08e-4823-bdb1-c3b2544a02e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e398f8d9-e08e-4823-bdb1-c3b2544a02e9
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e398f8d9-e08e-4823-bdb1-c3b2544a02e9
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
correlation: qa-d53d16ad-8b98-4439-9a3e-826154316633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d53d16ad-8b98-4439-9a3e-826154316633
Content-Type: application/json

--- request body ---
{"handle":"qa-c1dce1cea43b","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d53d16ad-8b98-4439-9a3e-826154316633
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d53d16ad-8b98-4439-9a3e-826154316633"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-394c76c3-38de-4e00-aa2d-11ac4933e16f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-394c76c3-38de-4e00-aa2d-11ac4933e16f
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-394c76c3-38de-4e00-aa2d-11ac4933e16f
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
correlation: qa-74944a51-6241-4726-95a9-4ad2e6804aec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74944a51-6241-4726-95a9-4ad2e6804aec
Content-Type: application/json

--- request body ---
{"handle":"qa-0d3a3be635e2","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74944a51-6241-4726-95a9-4ad2e6804aec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74944a51-6241-4726-95a9-4ad2e6804aec"}
```
