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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-dce0434d-81b0-4315-8af6-83318e24a534` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-bf7c5cd9-1abb-4fb2-b7f0-ce7b141f1ace` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-8aa95659-8f48-40a6-934e-1e979af86767` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 19 | `qa-277b76c0-ea0b-453e-a1b4-1ff528b00c18` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-bbaa8176-c43e-41bf-ae1e-7aba9481c833` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-fbb3029c-838c-4e9d-b6db-7bdac60ee9fb` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-b7603be5-6340-4e8c-bc4e-58d55c377e01` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2f46aeb9-7ec7-4110-8fac-fce3140b769f` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-cb396ba6-a94d-474f-bc47-30545f648528` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-bd49f5b4-55f9-4e86-8e47-d7d222de23fc` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-8ce0b4fe-91d7-41b0-bb87-299faab89c22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dce0434d-81b0-4315-8af6-83318e24a534

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dce0434d-81b0-4315-8af6-83318e24a534
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4037d34de1","displayName":"QA ae4037d34de1","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-dce0434d-81b0-4315-8af6-83318e24a534
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-ae4037d34de1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e5f76a6-9713-40dc-9655-56c6dd7102d8","handle":"qa-ae4037d34de1","displayName":"QA ae4037d34de1","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.361199217Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf7c5cd9-1abb-4fb2-b7f0-ce7b141f1ace

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf7c5cd9-1abb-4fb2-b7f0-ce7b141f1ace
Content-Type: application/json

--- request body ---
{"handle":"qa-4321287ecb7f","displayName":"QA 4321287ecb7f","password":"****","region":"us"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf7c5cd9-1abb-4fb2-b7f0-ce7b141f1ace
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-4321287ecb7f
X-Served-Region: us
Content-Length: 181

{"id":"acc_1184da76-931d-42ef-9cfe-312d2685ddca","handle":"qa-4321287ecb7f","displayName":"QA 4321287ecb7f","region":"us","role":"user","createdAt":"2026-12-04T03:19:50.396892270Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8aa95659-8f48-40a6-934e-1e979af86767

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aa95659-8f48-40a6-934e-1e979af86767
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4037d34de1","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8aa95659-8f48-40a6-934e-1e979af86767
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e5f76a6-9713-40dc-9655-56c6dd7102d8"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-4321287ecb7f
correlation: qa-277b76c0-ea0b-453e-a1b4-1ff528b00c18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-277b76c0-ea0b-453e-a1b4-1ff528b00c18
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-277b76c0-ea0b-453e-a1b4-1ff528b00c18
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

{"handle":"qa-4321287ecb7f","displayName":"QA 4321287ecb7f","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-4321287ecb7f
correlation: qa-bbaa8176-c43e-41bf-ae1e-7aba9481c833

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbaa8176-c43e-41bf-ae1e-7aba9481c833
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbaa8176-c43e-41bf-ae1e-7aba9481c833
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

{"handle":"qa-4321287ecb7f","displayName":"QA 4321287ecb7f","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-4321287ecb7f
correlation: qa-fbb3029c-838c-4e9d-b6db-7bdac60ee9fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbb3029c-838c-4e9d-b6db-7bdac60ee9fb
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbb3029c-838c-4e9d-b6db-7bdac60ee9fb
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

{"handle":"qa-4321287ecb7f","displayName":"QA 4321287ecb7f","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b7603be5-6340-4e8c-bc4e-58d55c377e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7603be5-6340-4e8c-bc4e-58d55c377e01
Content-Type: application/json

--- request body ---
{"handle":"qa-4321287ecb7f","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7603be5-6340-4e8c-bc4e-58d55c377e01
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1184da76-931d-42ef-9cfe-312d2685ddca"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f46aeb9-7ec7-4110-8fac-fce3140b769f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f46aeb9-7ec7-4110-8fac-fce3140b769f
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f46aeb9-7ec7-4110-8fac-fce3140b769f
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
correlation: qa-cb396ba6-a94d-474f-bc47-30545f648528

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb396ba6-a94d-474f-bc47-30545f648528
Content-Type: application/json

--- request body ---
{"handle":"qa-4321287ecb7f","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb396ba6-a94d-474f-bc47-30545f648528
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb396ba6-a94d-474f-bc47-30545f648528"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd49f5b4-55f9-4e86-8e47-d7d222de23fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd49f5b4-55f9-4e86-8e47-d7d222de23fc
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd49f5b4-55f9-4e86-8e47-d7d222de23fc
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
correlation: qa-8ce0b4fe-91d7-41b0-bb87-299faab89c22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ce0b4fe-91d7-41b0-bb87-299faab89c22
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4037d34de1","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ce0b4fe-91d7-41b0-bb87-299faab89c22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ce0b4fe-91d7-41b0-bb87-299faab89c22"}
```
