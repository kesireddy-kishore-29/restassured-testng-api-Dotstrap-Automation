# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 83 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-ea2f35dc-7b0c-4377-9bd2-4de84aae2d16` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-71f65e85-9709-4b1f-b944-ee11ebf46086` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-3893957f-eccd-4d60-9fc5-922dd7e15210` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-31e24536-25b2-4cf0-b705-36e04692a72d` |
| 5 | `GET /v1/accounts/me` | 200 | 20 | `qa-43875c37-4b0e-4ae2-ada7-9d9789566bb4` |
| 6 | `GET /v1/accounts/me` | 200 | 9 | `qa-bfa46acc-e82d-44d0-935f-2090f20bb129` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-161d4873-695a-4e4f-93af-7314a66d94d6` |
| 8 | `GET /v1/accounts/me` | 200 | 11 | `qa-d7598957-4f4f-4a9a-aec3-5d9ae6967be5` |
| 9 | `GET /v1/accounts/me` | 200 | 7 | `qa-8d8a91fa-775f-4f55-804e-5a20e352ea09` |
| 10 | `GET /v1/accounts/me` | 200 | 9 | `qa-56e4bb5d-e723-4202-9364-b11c3fae0404` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-b4ef1465-fa47-4be0-881b-05770f576c97` |
| 12 | `GET /v1/accounts/me` | 200 | 12 | `qa-abf58c10-d8f2-4558-a3d8-fdcac961cadc` |
| 13 | `GET /v1/accounts/me` | 200 | 9 | `qa-74b254dc-fb32-49b8-9776-1328d7bdf889` |
| 14 | `GET /v1/accounts/me` | 200 | 12 | `qa-3246738d-0c87-4959-8876-662789dec7c9` |
| 15 | `GET /v1/accounts/me` | 200 | 25 | `qa-3e336d6c-2d1c-4824-8de1-e87799800830` |
| 16 | `GET /v1/accounts/me` | 200 | 5 | `qa-0519e1bc-658c-457a-8742-d6dbd47d250d` |
| 17 | `GET /v1/accounts/me` | 200 | 6 | `qa-72f511e7-f916-479d-9609-86d4521d6b70` |
| 18 | `GET /v1/accounts/me` | 200 | 6 | `qa-6c38a2ef-42f8-48e0-97e2-ba6f408f9c1d` |
| 19 | `GET /v1/accounts/me` | 200 | 4 | `qa-71814a4a-6c45-41a8-bd8e-3eff229f53fc` |
| 20 | `GET /v1/accounts/me` | 200 | 10 | `qa-fc7f153c-1111-4c8e-8c50-7cdaeb6ce365` |
| 21 | `GET /v1/accounts/me` | 200 | 5 | `qa-a977cdd8-a190-4970-b4e2-a712475de3f8` |
| 22 | `GET /v1/accounts/me` | 200 | 6 | `qa-c5e26a39-14c4-4ffc-b028-c63ffb4926ba` |
| 23 | `GET /v1/accounts/me` | 200 | 4 | `qa-0574f7d3-57d1-45f4-b582-37bc0aa75311` |
| 24 | `GET /v1/accounts/me` | 200 | 4 | `qa-f669fe15-e288-414a-8be8-e922ac10e3ca` |
| 25 | `GET /v1/accounts/me` | 200 | 4 | `qa-2c194390-c86d-45a5-937f-7faa45fe8eaa` |
| 26 | `GET /v1/accounts/me` | 200 | 7 | `qa-4d9cc1b2-832c-452b-a91a-384edee95faa` |
| 27 | `GET /v1/accounts/me` | 200 | 5 | `qa-113e1df8-5da7-45d1-8202-790a819fe1e5` |
| 28 | `GET /v1/accounts/me` | 200 | 5 | `qa-abf1b947-c2af-4031-9fce-8ee9354d5eb4` |
| 29 | `GET /v1/accounts/me` | 200 | 17 | `qa-426e0b51-3a92-4ca9-8e0f-50a780972819` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-7b73839c-afff-4aba-a4fc-e12499cd3021` |
| 31 | `GET /v1/accounts/me` | 200 | 6 | `qa-74cf9ae7-7ae7-44a8-a8f3-45e0a725be7b` |
| 32 | `GET /v1/accounts/me` | 200 | 12 | `qa-b4ad6960-13e7-4113-850b-7676901262b4` |
| 33 | `GET /v1/accounts/me` | 200 | 6 | `qa-15feee8d-686c-4bca-9037-9d6f4666362e` |
| 34 | `GET /v1/accounts/me` | 200 | 6 | `qa-074d9457-0aff-4f9c-8c51-96d2eec249aa` |
| 35 | `GET /v1/accounts/me` | 200 | 5 | `qa-a544c51e-0670-4c84-8c47-506b08a24b70` |
| 36 | `GET /v1/accounts/me` | 200 | 4 | `qa-9caafca1-476f-4be3-9d84-c04740ca3328` |
| 37 | `GET /v1/accounts/me` | 200 | 8 | `qa-693bae22-3ed4-4e9c-8835-c4952ebb392e` |
| 38 | `GET /v1/accounts/me` | 200 | 14 | `qa-035f3684-6ebb-4f12-87bd-a846d6a93c81` |
| 39 | `GET /v1/accounts/me` | 200 | 13 | `qa-466a4fd1-6a82-4b75-b10a-14db4601ded6` |
| 40 | `GET /v1/accounts/me` | 200 | 10 | `qa-32b6be44-9847-4d81-b7c9-c3f9137b8b2d` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-99752b2d-5554-4d81-8897-7fa82d4a8ec0` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-d5fce8cf-fbf9-433d-9263-8b3f09b1189d` |
| 43 | `GET /v1/accounts/me` | 200 | 4 | `qa-a1a2603b-8dbe-47cd-b407-f526742c2bf7` |
| 44 | `GET /v1/accounts/me` | 200 | 4 | `qa-317bb62b-6262-427c-9451-d4aec10c031b` |
| 45 | `GET /v1/accounts/me` | 200 | 10 | `qa-e4633969-49f1-42ed-a51d-f4441889f792` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-ab0e3f99-313f-451c-ae14-f3a1c0873caf` |
| 47 | `GET /v1/accounts/me` | 200 | 10 | `qa-c97fc29a-340e-4968-86e6-4cfff5dc90b7` |
| 48 | `GET /v1/accounts/me` | 200 | 5 | `qa-aadc8f07-6cdc-4dad-a26b-038df5921e8e` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-007e904c-e8f0-4f1e-b2db-dbd43f0b8c5e` |
| 50 | `GET /v1/accounts/me` | 200 | 3 | `qa-0a18d10c-c2a6-426b-bc21-7489b877ef09` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-6abb351b-4573-4d11-ade7-4b9805801b22` |
| 52 | `GET /v1/accounts/me` | 200 | 5 | `qa-f27e4aed-7594-4730-8e17-b0db3b3a7dbf` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-8c778ec4-a98c-4bbc-a7e0-2a659629bbb1` |
| 54 | `GET /v1/accounts/me` | 200 | 3 | `qa-08e1a5d2-ce47-4c34-8510-9a184ea9f911` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-2b600f75-b2bc-4ded-a66d-509c2ce9c871` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-85172a32-0d26-4e78-8b99-501afe4bd8de` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-bb819794-6c0c-4d6d-a5bf-3a07a2703991` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-cf50b405-6705-4c00-bbd4-a8fbe616f27d` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-e7e0044d-c74f-41eb-ae56-61c783321e2d` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-648dc614-1758-45a7-afde-edd6f7428b65` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-ecf75d96-2154-4ea3-abf3-e009a86cf5b8` |
| 62 | `GET /v1/accounts/me` | 200 | 6 | `qa-25e58d1b-2204-402a-b775-75e48037c85f` |
| 63 | `GET /v1/accounts/me` | 429 | 6 | `qa-9ce460bb-6b9c-42ab-aa50-45f4ed97af71` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-a68c3168-78d1-4927-90ad-c3c67cf1a266` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-59c71bfc-fe53-4611-b275-4cd414bdbcc0` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-da56649f-3164-43e5-8ff6-f17f70f190d7` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-ad0a6f50-03b2-4b5c-bdac-0821d2039b9d` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-9fa06947-14b9-4e67-bba9-f2f9d081673c` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-6381e07f-d66e-4ea6-a65e-2c9fd7486c55` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-1403106b-b788-4df8-935b-f6d4f82d3dfd` |
| 71 | `GET /v1/accounts/me` | 429 | 3 | `qa-84726b7d-65bb-4578-b67b-116f4ea360d0` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-38694ef9-cd64-425d-aedd-aa34c9cada6a` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-876d7d0e-72fc-4870-a2cc-88f47d2df281` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-8025216b-1cc6-469d-8eca-c84c8f362d31` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-8f58ee92-52e6-4adc-a34a-559467ceb67a` |
| 76 | `GET /v1/accounts/me` | 429 | 3 | `qa-bce16c59-ac0c-4d38-9922-68e34ecb49f0` |
| 77 | `GET /v1/accounts/me` | 429 | 3 | `qa-063ab268-5545-47cc-ba2d-59e8a42ba67b` |
| 78 | `GET /v1/accounts/me` | 429 | 3 | `qa-9c08acb6-aa20-4ed1-b3ff-be310868a8ba` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-2702ecea-f569-42ff-893f-927bd72e3215` |
| 80 | `GET /v1/accounts/me` | 429 | 3 | `qa-02fef2a6-a0c1-496c-ab78-521ef7583b92` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-d5861c77-8742-44e9-866c-a95d39423430` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-6ff45286-a3f7-4b55-8104-27bda92df9c1` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-6f1fa1ca-2660-48b1-8f35-be01890593bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ea2f35dc-7b0c-4377-9bd2-4de84aae2d16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea2f35dc-7b0c-4377-9bd2-4de84aae2d16
Content-Type: application/json

--- request body ---
{"handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea2f35dc-7b0c-4377-9bd2-4de84aae2d16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-14efda8aa225
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-71f65e85-9709-4b1f-b944-ee11ebf46086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71f65e85-9709-4b1f-b944-ee11ebf46086
Content-Type: application/json

--- request body ---
{"handle":"qa-14efda8aa225","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-71f65e85-9709-4b1f-b944-ee11ebf46086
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3893957f-eccd-4d60-9fc5-922dd7e15210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3893957f-eccd-4d60-9fc5-922dd7e15210
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3893957f-eccd-4d60-9fc5-922dd7e15210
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

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-31e24536-25b2-4cf0-b705-36e04692a72d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e24536-25b2-4cf0-b705-36e04692a72d
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e24536-25b2-4cf0-b705-36e04692a72d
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
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-43875c37-4b0e-4ae2-ada7-9d9789566bb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43875c37-4b0e-4ae2-ada7-9d9789566bb4
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-43875c37-4b0e-4ae2-ada7-9d9789566bb4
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
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-bfa46acc-e82d-44d0-935f-2090f20bb129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa46acc-e82d-44d0-935f-2090f20bb129
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfa46acc-e82d-44d0-935f-2090f20bb129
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
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-161d4873-695a-4e4f-93af-7314a66d94d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-161d4873-695a-4e4f-93af-7314a66d94d6
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-161d4873-695a-4e4f-93af-7314a66d94d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7598957-4f4f-4a9a-aec3-5d9ae6967be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7598957-4f4f-4a9a-aec3-5d9ae6967be5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7598957-4f4f-4a9a-aec3-5d9ae6967be5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d8a91fa-775f-4f55-804e-5a20e352ea09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8a91fa-775f-4f55-804e-5a20e352ea09
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d8a91fa-775f-4f55-804e-5a20e352ea09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-56e4bb5d-e723-4202-9364-b11c3fae0404

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56e4bb5d-e723-4202-9364-b11c3fae0404
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-56e4bb5d-e723-4202-9364-b11c3fae0404
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4ef1465-fa47-4be0-881b-05770f576c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ef1465-fa47-4be0-881b-05770f576c97
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ef1465-fa47-4be0-881b-05770f576c97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-abf58c10-d8f2-4558-a3d8-fdcac961cadc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf58c10-d8f2-4558-a3d8-fdcac961cadc
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-abf58c10-d8f2-4558-a3d8-fdcac961cadc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-74b254dc-fb32-49b8-9776-1328d7bdf889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b254dc-fb32-49b8-9776-1328d7bdf889
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-74b254dc-fb32-49b8-9776-1328d7bdf889
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-3246738d-0c87-4959-8876-662789dec7c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3246738d-0c87-4959-8876-662789dec7c9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3246738d-0c87-4959-8876-662789dec7c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e336d6c-2d1c-4824-8de1-e87799800830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e336d6c-2d1c-4824-8de1-e87799800830
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e336d6c-2d1c-4824-8de1-e87799800830
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 47
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-0519e1bc-658c-457a-8742-d6dbd47d250d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0519e1bc-658c-457a-8742-d6dbd47d250d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0519e1bc-658c-457a-8742-d6dbd47d250d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 46
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-72f511e7-f916-479d-9609-86d4521d6b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f511e7-f916-479d-9609-86d4521d6b70
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f511e7-f916-479d-9609-86d4521d6b70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 45
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c38a2ef-42f8-48e0-97e2-ba6f408f9c1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c38a2ef-42f8-48e0-97e2-ba6f408f9c1d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c38a2ef-42f8-48e0-97e2-ba6f408f9c1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 44
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-71814a4a-6c45-41a8-bd8e-3eff229f53fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71814a4a-6c45-41a8-bd8e-3eff229f53fc
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-71814a4a-6c45-41a8-bd8e-3eff229f53fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 43
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc7f153c-1111-4c8e-8c50-7cdaeb6ce365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc7f153c-1111-4c8e-8c50-7cdaeb6ce365
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc7f153c-1111-4c8e-8c50-7cdaeb6ce365
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 42
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-a977cdd8-a190-4970-b4e2-a712475de3f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a977cdd8-a190-4970-b4e2-a712475de3f8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a977cdd8-a190-4970-b4e2-a712475de3f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 41
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5e26a39-14c4-4ffc-b028-c63ffb4926ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5e26a39-14c4-4ffc-b028-c63ffb4926ba
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5e26a39-14c4-4ffc-b028-c63ffb4926ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 40
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-0574f7d3-57d1-45f4-b582-37bc0aa75311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0574f7d3-57d1-45f4-b582-37bc0aa75311
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0574f7d3-57d1-45f4-b582-37bc0aa75311
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 39
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-f669fe15-e288-414a-8be8-e922ac10e3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f669fe15-e288-414a-8be8-e922ac10e3ca
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f669fe15-e288-414a-8be8-e922ac10e3ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c194390-c86d-45a5-937f-7faa45fe8eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c194390-c86d-45a5-937f-7faa45fe8eaa
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c194390-c86d-45a5-937f-7faa45fe8eaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d9cc1b2-832c-452b-a91a-384edee95faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d9cc1b2-832c-452b-a91a-384edee95faa
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d9cc1b2-832c-452b-a91a-384edee95faa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-113e1df8-5da7-45d1-8202-790a819fe1e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-113e1df8-5da7-45d1-8202-790a819fe1e5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-113e1df8-5da7-45d1-8202-790a819fe1e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-abf1b947-c2af-4031-9fce-8ee9354d5eb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf1b947-c2af-4031-9fce-8ee9354d5eb4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-abf1b947-c2af-4031-9fce-8ee9354d5eb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-426e0b51-3a92-4ca9-8e0f-50a780972819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426e0b51-3a92-4ca9-8e0f-50a780972819
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-426e0b51-3a92-4ca9-8e0f-50a780972819
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b73839c-afff-4aba-a4fc-e12499cd3021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b73839c-afff-4aba-a4fc-e12499cd3021
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b73839c-afff-4aba-a4fc-e12499cd3021
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-74cf9ae7-7ae7-44a8-a8f3-45e0a725be7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74cf9ae7-7ae7-44a8-a8f3-45e0a725be7b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-74cf9ae7-7ae7-44a8-a8f3-45e0a725be7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4ad6960-13e7-4113-850b-7676901262b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ad6960-13e7-4113-850b-7676901262b4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ad6960-13e7-4113-850b-7676901262b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-15feee8d-686c-4bca-9037-9d6f4666362e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15feee8d-686c-4bca-9037-9d6f4666362e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-15feee8d-686c-4bca-9037-9d6f4666362e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-074d9457-0aff-4f9c-8c51-96d2eec249aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074d9457-0aff-4f9c-8c51-96d2eec249aa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-074d9457-0aff-4f9c-8c51-96d2eec249aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-a544c51e-0670-4c84-8c47-506b08a24b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a544c51e-0670-4c84-8c47-506b08a24b70
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a544c51e-0670-4c84-8c47-506b08a24b70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-9caafca1-476f-4be3-9d84-c04740ca3328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9caafca1-476f-4be3-9d84-c04740ca3328
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9caafca1-476f-4be3-9d84-c04740ca3328
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-693bae22-3ed4-4e9c-8835-c4952ebb392e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693bae22-3ed4-4e9c-8835-c4952ebb392e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-693bae22-3ed4-4e9c-8835-c4952ebb392e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-035f3684-6ebb-4f12-87bd-a846d6a93c81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-035f3684-6ebb-4f12-87bd-a846d6a93c81
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-035f3684-6ebb-4f12-87bd-a846d6a93c81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-466a4fd1-6a82-4b75-b10a-14db4601ded6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-466a4fd1-6a82-4b75-b10a-14db4601ded6
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-466a4fd1-6a82-4b75-b10a-14db4601ded6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-32b6be44-9847-4d81-b7c9-c3f9137b8b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b6be44-9847-4d81-b7c9-c3f9137b8b2d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-32b6be44-9847-4d81-b7c9-c3f9137b8b2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-99752b2d-5554-4d81-8897-7fa82d4a8ec0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99752b2d-5554-4d81-8897-7fa82d4a8ec0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-99752b2d-5554-4d81-8897-7fa82d4a8ec0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5fce8cf-fbf9-433d-9263-8b3f09b1189d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fce8cf-fbf9-433d-9263-8b3f09b1189d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fce8cf-fbf9-433d-9263-8b3f09b1189d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1a2603b-8dbe-47cd-b407-f526742c2bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a2603b-8dbe-47cd-b407-f526742c2bf7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1a2603b-8dbe-47cd-b407-f526742c2bf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-317bb62b-6262-427c-9451-d4aec10c031b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-317bb62b-6262-427c-9451-d4aec10c031b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-317bb62b-6262-427c-9451-d4aec10c031b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4633969-49f1-42ed-a51d-f4441889f792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4633969-49f1-42ed-a51d-f4441889f792
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4633969-49f1-42ed-a51d-f4441889f792
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab0e3f99-313f-451c-ae14-f3a1c0873caf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab0e3f99-313f-451c-ae14-f3a1c0873caf
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab0e3f99-313f-451c-ae14-f3a1c0873caf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-c97fc29a-340e-4968-86e6-4cfff5dc90b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c97fc29a-340e-4968-86e6-4cfff5dc90b7
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c97fc29a-340e-4968-86e6-4cfff5dc90b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-aadc8f07-6cdc-4dad-a26b-038df5921e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aadc8f07-6cdc-4dad-a26b-038df5921e8e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-aadc8f07-6cdc-4dad-a26b-038df5921e8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-007e904c-e8f0-4f1e-b2db-dbd43f0b8c5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-007e904c-e8f0-4f1e-b2db-dbd43f0b8c5e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-007e904c-e8f0-4f1e-b2db-dbd43f0b8c5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a18d10c-c2a6-426b-bc21-7489b877ef09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a18d10c-c2a6-426b-bc21-7489b877ef09
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a18d10c-c2a6-426b-bc21-7489b877ef09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6abb351b-4573-4d11-ade7-4b9805801b22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6abb351b-4573-4d11-ade7-4b9805801b22
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6abb351b-4573-4d11-ade7-4b9805801b22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-f27e4aed-7594-4730-8e17-b0db3b3a7dbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f27e4aed-7594-4730-8e17-b0db3b3a7dbf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f27e4aed-7594-4730-8e17-b0db3b3a7dbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c778ec4-a98c-4bbc-a7e0-2a659629bbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c778ec4-a98c-4bbc-a7e0-2a659629bbb1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c778ec4-a98c-4bbc-a7e0-2a659629bbb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-08e1a5d2-ce47-4c34-8510-9a184ea9f911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08e1a5d2-ce47-4c34-8510-9a184ea9f911
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-08e1a5d2-ce47-4c34-8510-9a184ea9f911
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b600f75-b2bc-4ded-a66d-509c2ce9c871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b600f75-b2bc-4ded-a66d-509c2ce9c871
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b600f75-b2bc-4ded-a66d-509c2ce9c871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-85172a32-0d26-4e78-8b99-501afe4bd8de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85172a32-0d26-4e78-8b99-501afe4bd8de
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-85172a32-0d26-4e78-8b99-501afe4bd8de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb819794-6c0c-4d6d-a5bf-3a07a2703991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb819794-6c0c-4d6d-a5bf-3a07a2703991
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb819794-6c0c-4d6d-a5bf-3a07a2703991
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf50b405-6705-4c00-bbd4-a8fbe616f27d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf50b405-6705-4c00-bbd4-a8fbe616f27d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf50b405-6705-4c00-bbd4-a8fbe616f27d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7e0044d-c74f-41eb-ae56-61c783321e2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e0044d-c74f-41eb-ae56-61c783321e2d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7e0044d-c74f-41eb-ae56-61c783321e2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-648dc614-1758-45a7-afde-edd6f7428b65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-648dc614-1758-45a7-afde-edd6f7428b65
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-648dc614-1758-45a7-afde-edd6f7428b65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-ecf75d96-2154-4ea3-abf3-e009a86cf5b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecf75d96-2154-4ea3-abf3-e009a86cf5b8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecf75d96-2154-4ea3-abf3-e009a86cf5b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-25e58d1b-2204-402a-b775-75e48037c85f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e58d1b-2204-402a-b775-75e48037c85f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-25e58d1b-2204-402a-b775-75e48037c85f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ce460bb-6b9c-42ab-aa50-45f4ed97af71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ce460bb-6b9c-42ab-aa50-45f4ed97af71
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ce460bb-6b9c-42ab-aa50-45f4ed97af71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
Retry-After: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9ce460bb-6b9c-42ab-aa50-45f4ed97af71"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a68c3168-78d1-4927-90ad-c3c67cf1a266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68c3168-78d1-4927-90ad-c3c67cf1a266
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a68c3168-78d1-4927-90ad-c3c67cf1a266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a68c3168-78d1-4927-90ad-c3c67cf1a266"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-59c71bfc-fe53-4611-b275-4cd414bdbcc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59c71bfc-fe53-4611-b275-4cd414bdbcc0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59c71bfc-fe53-4611-b275-4cd414bdbcc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-59c71bfc-fe53-4611-b275-4cd414bdbcc0"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-da56649f-3164-43e5-8ff6-f17f70f190d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da56649f-3164-43e5-8ff6-f17f70f190d7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da56649f-3164-43e5-8ff6-f17f70f190d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-da56649f-3164-43e5-8ff6-f17f70f190d7"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad0a6f50-03b2-4b5c-bdac-0821d2039b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad0a6f50-03b2-4b5c-bdac-0821d2039b9d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad0a6f50-03b2-4b5c-bdac-0821d2039b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ad0a6f50-03b2-4b5c-bdac-0821d2039b9d"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-9fa06947-14b9-4e67-bba9-f2f9d081673c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fa06947-14b9-4e67-bba9-f2f9d081673c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9fa06947-14b9-4e67-bba9-f2f9d081673c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9fa06947-14b9-4e67-bba9-f2f9d081673c"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-6381e07f-d66e-4ea6-a65e-2c9fd7486c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6381e07f-d66e-4ea6-a65e-2c9fd7486c55
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6381e07f-d66e-4ea6-a65e-2c9fd7486c55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6381e07f-d66e-4ea6-a65e-2c9fd7486c55"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-1403106b-b788-4df8-935b-f6d4f82d3dfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1403106b-b788-4df8-935b-f6d4f82d3dfd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1403106b-b788-4df8-935b-f6d4f82d3dfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1403106b-b788-4df8-935b-f6d4f82d3dfd"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-84726b7d-65bb-4578-b67b-116f4ea360d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84726b7d-65bb-4578-b67b-116f4ea360d0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84726b7d-65bb-4578-b67b-116f4ea360d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-84726b7d-65bb-4578-b67b-116f4ea360d0"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-38694ef9-cd64-425d-aedd-aa34c9cada6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38694ef9-cd64-425d-aedd-aa34c9cada6a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38694ef9-cd64-425d-aedd-aa34c9cada6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-38694ef9-cd64-425d-aedd-aa34c9cada6a"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-876d7d0e-72fc-4870-a2cc-88f47d2df281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-876d7d0e-72fc-4870-a2cc-88f47d2df281
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-876d7d0e-72fc-4870-a2cc-88f47d2df281
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-876d7d0e-72fc-4870-a2cc-88f47d2df281"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-8025216b-1cc6-469d-8eca-c84c8f362d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8025216b-1cc6-469d-8eca-c84c8f362d31
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8025216b-1cc6-469d-8eca-c84c8f362d31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8025216b-1cc6-469d-8eca-c84c8f362d31"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f58ee92-52e6-4adc-a34a-559467ceb67a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f58ee92-52e6-4adc-a34a-559467ceb67a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f58ee92-52e6-4adc-a34a-559467ceb67a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8f58ee92-52e6-4adc-a34a-559467ceb67a"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-bce16c59-ac0c-4d38-9922-68e34ecb49f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bce16c59-ac0c-4d38-9922-68e34ecb49f0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bce16c59-ac0c-4d38-9922-68e34ecb49f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bce16c59-ac0c-4d38-9922-68e34ecb49f0"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-063ab268-5545-47cc-ba2d-59e8a42ba67b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063ab268-5545-47cc-ba2d-59e8a42ba67b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-063ab268-5545-47cc-ba2d-59e8a42ba67b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-063ab268-5545-47cc-ba2d-59e8a42ba67b"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c08acb6-aa20-4ed1-b3ff-be310868a8ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c08acb6-aa20-4ed1-b3ff-be310868a8ba
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c08acb6-aa20-4ed1-b3ff-be310868a8ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9c08acb6-aa20-4ed1-b3ff-be310868a8ba"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-2702ecea-f569-42ff-893f-927bd72e3215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2702ecea-f569-42ff-893f-927bd72e3215
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2702ecea-f569-42ff-893f-927bd72e3215
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2702ecea-f569-42ff-893f-927bd72e3215"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-02fef2a6-a0c1-496c-ab78-521ef7583b92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02fef2a6-a0c1-496c-ab78-521ef7583b92
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02fef2a6-a0c1-496c-ab78-521ef7583b92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-02fef2a6-a0c1-496c-ab78-521ef7583b92"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5861c77-8742-44e9-866c-a95d39423430

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5861c77-8742-44e9-866c-a95d39423430
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5861c77-8742-44e9-866c-a95d39423430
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

{"id":"acc_a274991f-0fc6-4eb9-b87b-d1ce701b8eb0","handle":"qa-14efda8aa225","displayName":"QA 14efda8aa225","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.338008126Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ff45286-a3f7-4b55-8104-27bda92df9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ff45286-a3f7-4b55-8104-27bda92df9c1
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ff45286-a3f7-4b55-8104-27bda92df9c1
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

## 83. POST /v1/auth/token

```text
#83 POST http://localhost:7070/v1/auth/token
correlation: qa-6f1fa1ca-2660-48b1-8f35-be01890593bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f1fa1ca-2660-48b1-8f35-be01890593bb
Content-Type: application/json

--- request body ---
{"handle":"qa-14efda8aa225","password":"****"}

--- response: 401 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f1fa1ca-2660-48b1-8f35-be01890593bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6f1fa1ca-2660-48b1-8f35-be01890593bb"}
```
