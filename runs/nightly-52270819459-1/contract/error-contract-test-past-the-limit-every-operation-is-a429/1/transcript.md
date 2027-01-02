# Transcript: Past its rate limit, a token gets a 429 problem from every operation

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#pastTheLimitEveryOperationIsA429` |
| Features | FEAT-RATE-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 102 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-9ba19be4-98b2-4adb-aabf-927d2c9d975f` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-5754a991-1306-4613-b30f-0fd5908fb1fa` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-0f95ccb3-87ff-4ed3-b366-1c0e84742234` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-02e6b2ec-d6c0-4205-b5ae-7d49f81d8fc6` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-9b70e717-8ed7-4d6a-beae-5dc92cc31498` |
| 6 | `GET /v1/accounts/me` | 200 | 15 | `qa-c8bd69e0-f468-4c6a-905b-5a6879b94206` |
| 7 | `GET /v1/accounts/me` | 200 | 14 | `qa-fb34dd17-ad50-4c13-b5ce-a18f3fca98e8` |
| 8 | `GET /v1/accounts/me` | 200 | 17 | `qa-cc7d3b32-dc1d-4238-9483-8746e2b87234` |
| 9 | `GET /v1/accounts/me` | 200 | 17 | `qa-ee595de1-513c-47eb-a509-4a781c8db65e` |
| 10 | `GET /v1/accounts/me` | 200 | 59 | `qa-96d16604-4a3e-4736-87e5-b7411171c0c4` |
| 11 | `GET /v1/accounts/me` | 200 | 51 | `qa-55cf8c30-4e9e-4c74-8812-8076e87215b8` |
| 12 | `GET /v1/accounts/me` | 200 | 21 | `qa-f9bcd0fe-d96e-458c-ab2d-c6577b611342` |
| 13 | `GET /v1/accounts/me` | 200 | 8 | `qa-86b14581-d564-49b1-b315-0238328b5c52` |
| 14 | `GET /v1/accounts/me` | 200 | 13 | `qa-3427469f-82f7-4edb-be92-92c6cc6adc08` |
| 15 | `GET /v1/accounts/me` | 200 | 16 | `qa-1d61149c-6781-4b25-a3d2-9faae2ac54f9` |
| 16 | `GET /v1/accounts/me` | 200 | 12 | `qa-147d0fc8-44c7-445f-b47d-9d28db52f5e9` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-9388adbf-c270-48e7-9d41-0eec80fedd32` |
| 18 | `GET /v1/accounts/me` | 200 | 9 | `qa-84b47ec8-45fa-4484-a978-467d578b1421` |
| 19 | `GET /v1/accounts/me` | 200 | 36 | `qa-996f6790-e960-4ecb-8d2d-353dd754f80c` |
| 20 | `GET /v1/accounts/me` | 200 | 24 | `qa-6f2e4d15-5739-4b3f-8b3b-566bd6f49e90` |
| 21 | `GET /v1/accounts/me` | 200 | 16 | `qa-21db5363-c82d-4864-b968-f7d7eeba2e5e` |
| 22 | `GET /v1/accounts/me` | 200 | 23 | `qa-3ec26098-a2a2-4aee-b5a1-3decf0cc1980` |
| 23 | `GET /v1/accounts/me` | 200 | 23 | `qa-e65ddd74-93bd-46ff-9583-8b56665a8b8f` |
| 24 | `GET /v1/accounts/me` | 200 | 14 | `qa-bd0938d3-2a3c-4711-a28f-b454036b4429` |
| 25 | `GET /v1/accounts/me` | 200 | 11 | `qa-8a85467e-a75f-4519-9a90-b4cc708942fd` |
| 26 | `GET /v1/accounts/me` | 200 | 15 | `qa-a5378899-3d53-433e-970a-f6133c48a138` |
| 27 | `GET /v1/accounts/me` | 200 | 16 | `qa-066b51cd-ead4-4c64-be1c-234f2f1056ab` |
| 28 | `GET /v1/accounts/me` | 200 | 19 | `qa-0c133f64-150b-4223-b357-c2364ed59726` |
| 29 | `GET /v1/accounts/me` | 200 | 15 | `qa-06eb4f0c-4b40-4421-bd59-acbf8a0f9864` |
| 30 | `GET /v1/accounts/me` | 200 | 16 | `qa-44fce32b-d0d9-44fd-ae9f-cfa3a3c0b7aa` |
| 31 | `GET /v1/accounts/me` | 200 | 13 | `qa-25e2bcd7-6c6a-4c50-9e3a-3bea6768e087` |
| 32 | `GET /v1/accounts/me` | 200 | 24 | `qa-5c814db0-d6ea-4a5a-a746-3bf90aecf3f3` |
| 33 | `GET /v1/accounts/me` | 200 | 20 | `qa-c6f78242-84c7-4329-ad2c-4fef8d1d7a3c` |
| 34 | `GET /v1/accounts/me` | 200 | 19 | `qa-898c9ee5-f95d-4cf4-98ed-af8b1bb33bf4` |
| 35 | `GET /v1/accounts/me` | 200 | 22 | `qa-48e35b9b-e522-4a89-96b7-10e5c1bde911` |
| 36 | `GET /v1/accounts/me` | 200 | 20 | `qa-22120116-7dac-44f2-9ba0-3767b6903ae0` |
| 37 | `GET /v1/accounts/me` | 200 | 13 | `qa-c0d49bab-6aa8-41f5-9ba9-610b22520126` |
| 38 | `GET /v1/accounts/me` | 200 | 25 | `qa-b272c63a-3848-435a-92b5-e77644d5e8b9` |
| 39 | `GET /v1/accounts/me` | 200 | 36 | `qa-d6dc692d-8a23-4798-a813-2d38f8c384d4` |
| 40 | `GET /v1/accounts/me` | 200 | 17 | `qa-0e60828b-027d-4121-b376-c33d5afda79d` |
| 41 | `GET /v1/accounts/me` | 200 | 16 | `qa-e9fd6daa-5bb2-4790-830c-a2d4407b6202` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-b033e8a0-48ad-4f82-95d1-8ea56e27bc7d` |
| 43 | `GET /v1/accounts/me` | 200 | 12 | `qa-92010964-018c-4e2b-9473-79a10418dc7c` |
| 44 | `GET /v1/accounts/me` | 200 | 12 | `qa-13a2e4c2-c909-4cad-807b-1f436425624d` |
| 45 | `GET /v1/accounts/me` | 200 | 11 | `qa-1889a0f8-7978-4905-93be-4f7a3541abfa` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-71c17bc4-575e-42fb-8eff-60be8656e2cf` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-5144655c-b93d-4d20-89b3-9cee3c39e3d7` |
| 48 | `GET /v1/accounts/me` | 200 | 10 | `qa-64220356-c0ba-4372-94be-8e0916b02089` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-787c162e-ee16-455c-bce1-8a95810af095` |
| 50 | `GET /v1/accounts/me` | 200 | 5 | `qa-ae990176-9d12-46be-a3fd-6c687f4df6e6` |
| 51 | `GET /v1/accounts/me` | 200 | 11 | `qa-1ed7889a-05de-4ab0-b8ee-e59abd9a8c7b` |
| 52 | `GET /v1/accounts/me` | 200 | 17 | `qa-acb45c78-820f-46d5-b219-a847297b09e4` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-5e6fe592-7c17-4ea8-9f30-ab0e1e935f14` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-9d018edb-a6be-4103-8232-66c510849f75` |
| 55 | `GET /v1/accounts/me` | 200 | 11 | `qa-0625c3c5-b734-47f0-b7a9-04750b073b02` |
| 56 | `GET /v1/accounts/me` | 200 | 12 | `qa-adef7b19-51f6-4156-b92e-22bb9af291eb` |
| 57 | `GET /v1/accounts/me` | 200 | 12 | `qa-c3e9b1a3-5c01-40fc-8592-8760f72c715a` |
| 58 | `GET /v1/accounts/me` | 200 | 13 | `qa-f3c448d1-c086-45a2-a897-c8a6f7ce7d13` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-54268f7b-b155-4031-8299-8aa33880cabf` |
| 60 | `GET /v1/accounts/me` | 200 | 10 | `qa-8b9856e9-b897-40c2-96c5-d24bec8e7fb2` |
| 61 | `GET /v1/accounts/me` | 200 | 9 | `qa-fd666b90-b35c-43da-87a2-69ecbdfed746` |
| 62 | `GET /v1/accounts/me` | 200 | 10 | `qa-ffe9e6cf-baf4-402d-9db3-592210e74294` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-c498f6e4-cca9-410e-b763-72ff4a83b269` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-a0dfb28b-602a-4203-8e8f-d0a8bd2ab1a9` |
| 65 | `POST /v1/auth/token` | 429 | 3 | `qa-07478312-7a22-4e82-b33b-660340fd0c7b` |
| 66 | `POST /v1/accounts` | 429 | 13 | `qa-5f085e92-f03b-4cba-80eb-8f49c1ddf315` |
| 67 | `GET /v1/accounts/me` | 429 | 15 | `qa-9f553e60-3e0a-4e9a-9f39-2369a1225d01` |
| 68 | `PATCH /v1/accounts/me` | 429 | 10 | `qa-7f502ad0-987c-4bae-aa09-f2d79563da32` |
| 69 | `DELETE /v1/accounts/me` | 429 | 10 | `qa-13ca880e-edd2-4b17-81ee-2098bcbe37c9` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-80454040-4333-4fb3-800c-d36af3c42126` |
| 71 | `POST /v1/conversations` | 429 | 7 | `qa-372ff521-9ff9-4c57-90f5-c9dbe288e7b1` |
| 72 | `GET /v1/conversations` | 429 | 2 | `qa-8c0ec226-5d8e-48a4-a1e8-12d610b88660` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-6aba3b53-8826-4297-972d-dc776eb87e33` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-b7388760-2ec3-477d-b921-9edd685c48ac` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 5 | `qa-5d43b006-3ae0-4dff-8cad-4035754f48d3` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 5 | `qa-2181af24-42b5-446e-b896-6804ed242b36` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-04db5736-3e9c-4bbc-a891-d297c4a0aa33` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-e6e5d09d-a4b8-4a3e-a193-dd1b612f48de` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-ae5c3ea8-b9cd-4f96-81f3-15e84bba2200` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-cb09f605-ae38-434f-8374-d8b857fcedd6` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-08fca7e0-b3d6-4972-9521-ad0a8baaf0eb` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-11158fb5-8f13-40a7-95a6-435cda87463b` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-169a8d87-307b-421a-92f8-05f0f501176f` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-761f2ffe-bbfe-446a-b34f-a8ceb3f59603` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-de98dbc1-9f93-49d3-8d33-cb25298ed6d5` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-ac0ecff0-e1d3-4f81-8e55-cb4e34ed08dc` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-f9698453-f474-495b-ae7b-85c3ac5e2464` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-b7cc1989-7381-4ee7-921a-b0c758d7e506` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-fc29cf6d-3c72-47ee-bf22-fa9e575df0d2` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-b2760d30-0135-41d4-aba7-4aa2fe4f5ad1` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-bbe9b161-518e-4a2b-9c5e-385d746a6c71` |
| 92 | `GET /v1/accounts/me` | 429 | 5 | `qa-bd44dcac-761f-4650-8e3b-6d94961aaf1c` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-1c3319e8-3d13-4cfc-a6c2-c0ea4e046027` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-8d832972-65ba-4f0e-b4cf-202ad4e1eb8f` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-4bf879c6-5cd0-4695-a358-89a3a2a89d7e` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-a64f7aaf-2d0c-48b8-951b-fb0b00581bc5` |
| 97 | `GET /v1/accounts/me` | 200 | 5 | `qa-ae4c6271-4d96-4816-ba41-0da89c9a780e` |
| 98 | `POST /v1/auth/token` | 200 | 11 | `qa-1e847165-de64-4c53-93f1-23ff51fa43c3` |
| 99 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b529fca7-06a0-4a89-b862-484abdd83139` |
| 100 | `POST /v1/auth/token` | 401 | 6 | `qa-333a2ebf-8a37-43ed-92ba-de498839968e` |
| 101 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b169885a-9752-472f-a958-d6ebdf8cb2c7` |
| 102 | `POST /v1/auth/token` | 401 | 3 | `qa-75a4fda5-d47b-4f2a-8359-95b38a598314` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ba19be4-98b2-4adb-aabf-927d2c9d975f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ba19be4-98b2-4adb-aabf-927d2c9d975f
Content-Type: application/json

--- request body ---
{"handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ba19be4-98b2-4adb-aabf-927d2c9d975f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-1d243abc258f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5754a991-1306-4613-b30f-0fd5908fb1fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5754a991-1306-4613-b30f-0fd5908fb1fa
Content-Type: application/json

--- request body ---
{"handle":"qa-fac5d3a4b096","displayName":"QA fac5d3a4b096","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5754a991-1306-4613-b30f-0fd5908fb1fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-fac5d3a4b096
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23ea7b42-79ba-4a94-8b12-bf5ab4b5360f","handle":"qa-fac5d3a4b096","displayName":"QA fac5d3a4b096","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.118133601Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0f95ccb3-87ff-4ed3-b366-1c0e84742234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f95ccb3-87ff-4ed3-b366-1c0e84742234
Content-Type: application/json

--- request body ---
{"handle":"qa-1d243abc258f","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f95ccb3-87ff-4ed3-b366-1c0e84742234
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-02e6b2ec-d6c0-4205-b5ae-7d49f81d8fc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02e6b2ec-d6c0-4205-b5ae-7d49f81d8fc6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fac5d3a4b096","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-02e6b2ec-d6c0-4205-b5ae-7d49f81d8fc6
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
Location: /v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d","subject":"Error contract","status":"open","region":"eu","participants":["qa-1d243abc258f","qa-fac5d3a4b096"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.189775596Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b70e717-8ed7-4d6a-beae-5dc92cc31498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b70e717-8ed7-4d6a-beae-5dc92cc31498
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b70e717-8ed7-4d6a-beae-5dc92cc31498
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8bd69e0-f468-4c6a-905b-5a6879b94206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8bd69e0-f468-4c6a-905b-5a6879b94206
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8bd69e0-f468-4c6a-905b-5a6879b94206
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb34dd17-ad50-4c13-b5ce-a18f3fca98e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb34dd17-ad50-4c13-b5ce-a18f3fca98e8
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb34dd17-ad50-4c13-b5ce-a18f3fca98e8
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc7d3b32-dc1d-4238-9483-8746e2b87234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc7d3b32-dc1d-4238-9483-8746e2b87234
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc7d3b32-dc1d-4238-9483-8746e2b87234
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee595de1-513c-47eb-a509-4a781c8db65e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee595de1-513c-47eb-a509-4a781c8db65e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee595de1-513c-47eb-a509-4a781c8db65e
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-96d16604-4a3e-4736-87e5-b7411171c0c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d16604-4a3e-4736-87e5-b7411171c0c4
Content-Type: application/json

--- response: 200 in 59 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-96d16604-4a3e-4736-87e5-b7411171c0c4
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-55cf8c30-4e9e-4c74-8812-8076e87215b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55cf8c30-4e9e-4c74-8812-8076e87215b8
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-55cf8c30-4e9e-4c74-8812-8076e87215b8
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9bcd0fe-d96e-458c-ab2d-c6577b611342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9bcd0fe-d96e-458c-ab2d-c6577b611342
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9bcd0fe-d96e-458c-ab2d-c6577b611342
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-86b14581-d564-49b1-b315-0238328b5c52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86b14581-d564-49b1-b315-0238328b5c52
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-86b14581-d564-49b1-b315-0238328b5c52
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-3427469f-82f7-4edb-be92-92c6cc6adc08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3427469f-82f7-4edb-be92-92c6cc6adc08
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3427469f-82f7-4edb-be92-92c6cc6adc08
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d61149c-6781-4b25-a3d2-9faae2ac54f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d61149c-6781-4b25-a3d2-9faae2ac54f9
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d61149c-6781-4b25-a3d2-9faae2ac54f9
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-147d0fc8-44c7-445f-b47d-9d28db52f5e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-147d0fc8-44c7-445f-b47d-9d28db52f5e9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-147d0fc8-44c7-445f-b47d-9d28db52f5e9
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-9388adbf-c270-48e7-9d41-0eec80fedd32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9388adbf-c270-48e7-9d41-0eec80fedd32
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9388adbf-c270-48e7-9d41-0eec80fedd32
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-84b47ec8-45fa-4484-a978-467d578b1421

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b47ec8-45fa-4484-a978-467d578b1421
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b47ec8-45fa-4484-a978-467d578b1421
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-996f6790-e960-4ecb-8d2d-353dd754f80c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-996f6790-e960-4ecb-8d2d-353dd754f80c
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-996f6790-e960-4ecb-8d2d-353dd754f80c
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f2e4d15-5739-4b3f-8b3b-566bd6f49e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2e4d15-5739-4b3f-8b3b-566bd6f49e90
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2e4d15-5739-4b3f-8b3b-566bd6f49e90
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-21db5363-c82d-4864-b968-f7d7eeba2e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21db5363-c82d-4864-b968-f7d7eeba2e5e
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-21db5363-c82d-4864-b968-f7d7eeba2e5e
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ec26098-a2a2-4aee-b5a1-3decf0cc1980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ec26098-a2a2-4aee-b5a1-3decf0cc1980
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ec26098-a2a2-4aee-b5a1-3decf0cc1980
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-e65ddd74-93bd-46ff-9583-8b56665a8b8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e65ddd74-93bd-46ff-9583-8b56665a8b8f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e65ddd74-93bd-46ff-9583-8b56665a8b8f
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd0938d3-2a3c-4711-a28f-b454036b4429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd0938d3-2a3c-4711-a28f-b454036b4429
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd0938d3-2a3c-4711-a28f-b454036b4429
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a85467e-a75f-4519-9a90-b4cc708942fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a85467e-a75f-4519-9a90-b4cc708942fd
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a85467e-a75f-4519-9a90-b4cc708942fd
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5378899-3d53-433e-970a-f6133c48a138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5378899-3d53-433e-970a-f6133c48a138
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5378899-3d53-433e-970a-f6133c48a138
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-066b51cd-ead4-4c64-be1c-234f2f1056ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-066b51cd-ead4-4c64-be1c-234f2f1056ab
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-066b51cd-ead4-4c64-be1c-234f2f1056ab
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c133f64-150b-4223-b357-c2364ed59726

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c133f64-150b-4223-b357-c2364ed59726
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c133f64-150b-4223-b357-c2364ed59726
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-06eb4f0c-4b40-4421-bd59-acbf8a0f9864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06eb4f0c-4b40-4421-bd59-acbf8a0f9864
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-06eb4f0c-4b40-4421-bd59-acbf8a0f9864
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-44fce32b-d0d9-44fd-ae9f-cfa3a3c0b7aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44fce32b-d0d9-44fd-ae9f-cfa3a3c0b7aa
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-44fce32b-d0d9-44fd-ae9f-cfa3a3c0b7aa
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-25e2bcd7-6c6a-4c50-9e3a-3bea6768e087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e2bcd7-6c6a-4c50-9e3a-3bea6768e087
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-25e2bcd7-6c6a-4c50-9e3a-3bea6768e087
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c814db0-d6ea-4a5a-a746-3bf90aecf3f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c814db0-d6ea-4a5a-a746-3bf90aecf3f3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c814db0-d6ea-4a5a-a746-3bf90aecf3f3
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6f78242-84c7-4329-ad2c-4fef8d1d7a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f78242-84c7-4329-ad2c-4fef8d1d7a3c
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f78242-84c7-4329-ad2c-4fef8d1d7a3c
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-898c9ee5-f95d-4cf4-98ed-af8b1bb33bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-898c9ee5-f95d-4cf4-98ed-af8b1bb33bf4
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-898c9ee5-f95d-4cf4-98ed-af8b1bb33bf4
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-48e35b9b-e522-4a89-96b7-10e5c1bde911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48e35b9b-e522-4a89-96b7-10e5c1bde911
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-48e35b9b-e522-4a89-96b7-10e5c1bde911
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-22120116-7dac-44f2-9ba0-3767b6903ae0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22120116-7dac-44f2-9ba0-3767b6903ae0
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-22120116-7dac-44f2-9ba0-3767b6903ae0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0d49bab-6aa8-41f5-9ba9-610b22520126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0d49bab-6aa8-41f5-9ba9-610b22520126
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0d49bab-6aa8-41f5-9ba9-610b22520126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-b272c63a-3848-435a-92b5-e77644d5e8b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b272c63a-3848-435a-92b5-e77644d5e8b9
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-b272c63a-3848-435a-92b5-e77644d5e8b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6dc692d-8a23-4798-a813-2d38f8c384d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6dc692d-8a23-4798-a813-2d38f8c384d4
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6dc692d-8a23-4798-a813-2d38f8c384d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e60828b-027d-4121-b376-c33d5afda79d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e60828b-027d-4121-b376-c33d5afda79d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e60828b-027d-4121-b376-c33d5afda79d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9fd6daa-5bb2-4790-830c-a2d4407b6202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9fd6daa-5bb2-4790-830c-a2d4407b6202
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9fd6daa-5bb2-4790-830c-a2d4407b6202
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-b033e8a0-48ad-4f82-95d1-8ea56e27bc7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b033e8a0-48ad-4f82-95d1-8ea56e27bc7d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-b033e8a0-48ad-4f82-95d1-8ea56e27bc7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-92010964-018c-4e2b-9473-79a10418dc7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92010964-018c-4e2b-9473-79a10418dc7c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-92010964-018c-4e2b-9473-79a10418dc7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-13a2e4c2-c909-4cad-807b-1f436425624d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13a2e4c2-c909-4cad-807b-1f436425624d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-13a2e4c2-c909-4cad-807b-1f436425624d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-1889a0f8-7978-4905-93be-4f7a3541abfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1889a0f8-7978-4905-93be-4f7a3541abfa
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1889a0f8-7978-4905-93be-4f7a3541abfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-71c17bc4-575e-42fb-8eff-60be8656e2cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71c17bc4-575e-42fb-8eff-60be8656e2cf
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-71c17bc4-575e-42fb-8eff-60be8656e2cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-5144655c-b93d-4d20-89b3-9cee3c39e3d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5144655c-b93d-4d20-89b3-9cee3c39e3d7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5144655c-b93d-4d20-89b3-9cee3c39e3d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-64220356-c0ba-4372-94be-8e0916b02089

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64220356-c0ba-4372-94be-8e0916b02089
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-64220356-c0ba-4372-94be-8e0916b02089
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-787c162e-ee16-455c-bce1-8a95810af095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-787c162e-ee16-455c-bce1-8a95810af095
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-787c162e-ee16-455c-bce1-8a95810af095
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae990176-9d12-46be-a3fd-6c687f4df6e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae990176-9d12-46be-a3fd-6c687f4df6e6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae990176-9d12-46be-a3fd-6c687f4df6e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ed7889a-05de-4ab0-b8ee-e59abd9a8c7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ed7889a-05de-4ab0-b8ee-e59abd9a8c7b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ed7889a-05de-4ab0-b8ee-e59abd9a8c7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-acb45c78-820f-46d5-b219-a847297b09e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acb45c78-820f-46d5-b219-a847297b09e4
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-acb45c78-820f-46d5-b219-a847297b09e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e6fe592-7c17-4ea8-9f30-ab0e1e935f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6fe592-7c17-4ea8-9f30-ab0e1e935f14
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6fe592-7c17-4ea8-9f30-ab0e1e935f14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d018edb-a6be-4103-8232-66c510849f75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d018edb-a6be-4103-8232-66c510849f75
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d018edb-a6be-4103-8232-66c510849f75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-0625c3c5-b734-47f0-b7a9-04750b073b02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0625c3c5-b734-47f0-b7a9-04750b073b02
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0625c3c5-b734-47f0-b7a9-04750b073b02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-adef7b19-51f6-4156-b92e-22bb9af291eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adef7b19-51f6-4156-b92e-22bb9af291eb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-adef7b19-51f6-4156-b92e-22bb9af291eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3e9b1a3-5c01-40fc-8592-8760f72c715a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3e9b1a3-5c01-40fc-8592-8760f72c715a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3e9b1a3-5c01-40fc-8592-8760f72c715a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3c448d1-c086-45a2-a897-c8a6f7ce7d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3c448d1-c086-45a2-a897-c8a6f7ce7d13
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3c448d1-c086-45a2-a897-c8a6f7ce7d13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-54268f7b-b155-4031-8299-8aa33880cabf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54268f7b-b155-4031-8299-8aa33880cabf
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-54268f7b-b155-4031-8299-8aa33880cabf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b9856e9-b897-40c2-96c5-d24bec8e7fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b9856e9-b897-40c2-96c5-d24bec8e7fb2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b9856e9-b897-40c2-96c5-d24bec8e7fb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd666b90-b35c-43da-87a2-69ecbdfed746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd666b90-b35c-43da-87a2-69ecbdfed746
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd666b90-b35c-43da-87a2-69ecbdfed746
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffe9e6cf-baf4-402d-9db3-592210e74294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffe9e6cf-baf4-402d-9db3-592210e74294
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffe9e6cf-baf4-402d-9db3-592210e74294
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-c498f6e4-cca9-410e-b763-72ff4a83b269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c498f6e4-cca9-410e-b763-72ff4a83b269
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c498f6e4-cca9-410e-b763-72ff4a83b269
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a0dfb28b-602a-4203-8e8f-d0a8bd2ab1a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0dfb28b-602a-4203-8e8f-d0a8bd2ab1a9
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0dfb28b-602a-4203-8e8f-d0a8bd2ab1a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a0dfb28b-602a-4203-8e8f-d0a8bd2ab1a9"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-07478312-7a22-4e82-b33b-660340fd0c7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07478312-7a22-4e82-b33b-660340fd0c7b
Content-Type: application/json

--- request body ---
{"handle":"qa-1d243abc258f","password":"****"}

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07478312-7a22-4e82-b33b-660340fd0c7b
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
Content-Length: 240

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-07478312-7a22-4e82-b33b-660340fd0c7b"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-5f085e92-f03b-4cba-80eb-8f49c1ddf315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f085e92-f03b-4cba-80eb-8f49c1ddf315
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3bc121abc6","displayName":"QA 1c3bc121abc6","password":"****","region":"eu"}

--- response: 429 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f085e92-f03b-4cba-80eb-8f49c1ddf315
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
Content-Length: 238

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-5f085e92-f03b-4cba-80eb-8f49c1ddf315"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f553e60-3e0a-4e9a-9f39-2369a1225d01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f553e60-3e0a-4e9a-9f39-2369a1225d01
Content-Type: application/json

--- response: 429 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f553e60-3e0a-4e9a-9f39-2369a1225d01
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9f553e60-3e0a-4e9a-9f39-2369a1225d01"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7f502ad0-987c-4bae-aa09-f2d79563da32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f502ad0-987c-4bae-aa09-f2d79563da32
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f502ad0-987c-4bae-aa09-f2d79563da32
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f502ad0-987c-4bae-aa09-f2d79563da32"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13ca880e-edd2-4b17-81ee-2098bcbe37c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ca880e-edd2-4b17-81ee-2098bcbe37c9
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13ca880e-edd2-4b17-81ee-2098bcbe37c9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-13ca880e-edd2-4b17-81ee-2098bcbe37c9"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-1d243abc258f
correlation: qa-80454040-4333-4fb3-800c-d36af3c42126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80454040-4333-4fb3-800c-d36af3c42126
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80454040-4333-4fb3-800c-d36af3c42126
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
Content-Length: 254

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-1d243abc258f","correlationId":"qa-80454040-4333-4fb3-800c-d36af3c42126"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-372ff521-9ff9-4c57-90f5-c9dbe288e7b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-372ff521-9ff9-4c57-90f5-c9dbe288e7b1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1d243abc258f","subject":"Probe","message":"Hi"}

--- response: 429 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-372ff521-9ff9-4c57-90f5-c9dbe288e7b1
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
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-372ff521-9ff9-4c57-90f5-c9dbe288e7b1"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-8c0ec226-5d8e-48a4-a1e8-12d610b88660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c0ec226-5d8e-48a4-a1e8-12d610b88660
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c0ec226-5d8e-48a4-a1e8-12d610b88660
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
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-8c0ec226-5d8e-48a4-a1e8-12d610b88660"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d
correlation: qa-6aba3b53-8826-4297-972d-dc776eb87e33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aba3b53-8826-4297-972d-dc776eb87e33
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6aba3b53-8826-4297-972d-dc776eb87e33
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
Content-Length: 284

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d","correlationId":"qa-6aba3b53-8826-4297-972d-dc776eb87e33"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/messages
correlation: qa-b7388760-2ec3-477d-b921-9edd685c48ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7388760-2ec3-477d-b921-9edd685c48ac
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7388760-2ec3-477d-b921-9edd685c48ac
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
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/messages","correlationId":"qa-b7388760-2ec3-477d-b921-9edd685c48ac"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/messages
correlation: qa-5d43b006-3ae0-4dff-8cad-4035754f48d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d43b006-3ae0-4dff-8cad-4035754f48d3
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d43b006-3ae0-4dff-8cad-4035754f48d3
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
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/messages","correlationId":"qa-5d43b006-3ae0-4dff-8cad-4035754f48d3"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/read
correlation: qa-2181af24-42b5-446e-b896-6804ed242b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2181af24-42b5-446e-b896-6804ed242b36
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2181af24-42b5-446e-b896-6804ed242b36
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
Content-Length: 289

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/read","correlationId":"qa-2181af24-42b5-446e-b896-6804ed242b36"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/close
correlation: qa-04db5736-3e9c-4bbc-a891-d297c4a0aa33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04db5736-3e9c-4bbc-a891-d297c4a0aa33
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04db5736-3e9c-4bbc-a891-d297c4a0aa33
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
Content-Length: 290

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e8a322fa-0c55-4524-9b75-f491ab628f2d/close","correlationId":"qa-04db5736-3e9c-4bbc-a891-d297c4a0aa33"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-e6e5d09d-a4b8-4a3e-a193-dd1b612f48de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6e5d09d-a4b8-4a3e-a193-dd1b612f48de
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6e5d09d-a4b8-4a3e-a193-dd1b612f48de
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
Content-Length: 245

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-e6e5d09d-a4b8-4a3e-a193-dd1b612f48de"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ae5c3ea8-b9cd-4f96-81f3-15e84bba2200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae5c3ea8-b9cd-4f96-81f3-15e84bba2200
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae5c3ea8-b9cd-4f96-81f3-15e84bba2200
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
Content-Length: 244

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-ae5c3ea8-b9cd-4f96-81f3-15e84bba2200"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cb09f605-ae38-434f-8374-d8b857fcedd6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a3ad1854dfc446a69db27bc584fcb091
X-Correlation-Id: qa-cb09f605-ae38-434f-8374-d8b857fcedd6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb09f605-ae38-434f-8374-d8b857fcedd6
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
Content-Length: 247

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-cb09f605-ae38-434f-8374-d8b857fcedd6"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-08fca7e0-b3d6-4972-9521-ad0a8baaf0eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08fca7e0-b3d6-4972-9521-ad0a8baaf0eb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08fca7e0-b3d6-4972-9521-ad0a8baaf0eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-08fca7e0-b3d6-4972-9521-ad0a8baaf0eb"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-11158fb5-8f13-40a7-95a6-435cda87463b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11158fb5-8f13-40a7-95a6-435cda87463b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11158fb5-8f13-40a7-95a6-435cda87463b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-11158fb5-8f13-40a7-95a6-435cda87463b"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-169a8d87-307b-421a-92f8-05f0f501176f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-169a8d87-307b-421a-92f8-05f0f501176f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-169a8d87-307b-421a-92f8-05f0f501176f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-169a8d87-307b-421a-92f8-05f0f501176f"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-761f2ffe-bbfe-446a-b34f-a8ceb3f59603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761f2ffe-bbfe-446a-b34f-a8ceb3f59603
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-761f2ffe-bbfe-446a-b34f-a8ceb3f59603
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-761f2ffe-bbfe-446a-b34f-a8ceb3f59603"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-de98dbc1-9f93-49d3-8d33-cb25298ed6d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de98dbc1-9f93-49d3-8d33-cb25298ed6d5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de98dbc1-9f93-49d3-8d33-cb25298ed6d5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-de98dbc1-9f93-49d3-8d33-cb25298ed6d5"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac0ecff0-e1d3-4f81-8e55-cb4e34ed08dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac0ecff0-e1d3-4f81-8e55-cb4e34ed08dc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac0ecff0-e1d3-4f81-8e55-cb4e34ed08dc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ac0ecff0-e1d3-4f81-8e55-cb4e34ed08dc"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9698453-f474-495b-ae7b-85c3ac5e2464

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9698453-f474-495b-ae7b-85c3ac5e2464
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9698453-f474-495b-ae7b-85c3ac5e2464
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f9698453-f474-495b-ae7b-85c3ac5e2464"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7cc1989-7381-4ee7-921a-b0c758d7e506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7cc1989-7381-4ee7-921a-b0c758d7e506
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7cc1989-7381-4ee7-921a-b0c758d7e506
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b7cc1989-7381-4ee7-921a-b0c758d7e506"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc29cf6d-3c72-47ee-bf22-fa9e575df0d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc29cf6d-3c72-47ee-bf22-fa9e575df0d2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc29cf6d-3c72-47ee-bf22-fa9e575df0d2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fc29cf6d-3c72-47ee-bf22-fa9e575df0d2"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2760d30-0135-41d4-aba7-4aa2fe4f5ad1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2760d30-0135-41d4-aba7-4aa2fe4f5ad1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2760d30-0135-41d4-aba7-4aa2fe4f5ad1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b2760d30-0135-41d4-aba7-4aa2fe4f5ad1"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbe9b161-518e-4a2b-9c5e-385d746a6c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbe9b161-518e-4a2b-9c5e-385d746a6c71
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbe9b161-518e-4a2b-9c5e-385d746a6c71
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bbe9b161-518e-4a2b-9c5e-385d746a6c71"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd44dcac-761f-4650-8e3b-6d94961aaf1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd44dcac-761f-4650-8e3b-6d94961aaf1c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd44dcac-761f-4650-8e3b-6d94961aaf1c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd44dcac-761f-4650-8e3b-6d94961aaf1c"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c3319e8-3d13-4cfc-a6c2-c0ea4e046027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3319e8-3d13-4cfc-a6c2-c0ea4e046027
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c3319e8-3d13-4cfc-a6c2-c0ea4e046027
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1c3319e8-3d13-4cfc-a6c2-c0ea4e046027"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d832972-65ba-4f0e-b4cf-202ad4e1eb8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d832972-65ba-4f0e-b4cf-202ad4e1eb8f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d832972-65ba-4f0e-b4cf-202ad4e1eb8f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8d832972-65ba-4f0e-b4cf-202ad4e1eb8f"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-4bf879c6-5cd0-4695-a358-89a3a2a89d7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf879c6-5cd0-4695-a358-89a3a2a89d7e
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bf879c6-5cd0-4695-a358-89a3a2a89d7e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4bf879c6-5cd0-4695-a358-89a3a2a89d7e"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-a64f7aaf-2d0c-48b8-951b-fb0b00581bc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a64f7aaf-2d0c-48b8-951b-fb0b00581bc5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a64f7aaf-2d0c-48b8-951b-fb0b00581bc5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a64f7aaf-2d0c-48b8-951b-fb0b00581bc5"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae4c6271-4d96-4816-ba41-0da89c9a780e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae4c6271-4d96-4816-ba41-0da89c9a780e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae4c6271-4d96-4816-ba41-0da89c9a780e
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

{"id":"acc_4e6a6592-c39c-4362-b08d-4b42d317ab02","handle":"qa-1d243abc258f","displayName":"QA 1d243abc258f","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.097879772Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-1e847165-de64-4c53-93f1-23ff51fa43c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e847165-de64-4c53-93f1-23ff51fa43c3
Content-Type: application/json

--- request body ---
{"handle":"qa-fac5d3a4b096","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e847165-de64-4c53-93f1-23ff51fa43c3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23ea7b42-79ba-4a94-8b12-bf5ab4b5360f"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b529fca7-06a0-4a89-b862-484abdd83139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b529fca7-06a0-4a89-b862-484abdd83139
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b529fca7-06a0-4a89-b862-484abdd83139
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

## 100. POST /v1/auth/token

```text
#100 POST http://localhost:7070/v1/auth/token
correlation: qa-333a2ebf-8a37-43ed-92ba-de498839968e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-333a2ebf-8a37-43ed-92ba-de498839968e
Content-Type: application/json

--- request body ---
{"handle":"qa-fac5d3a4b096","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-333a2ebf-8a37-43ed-92ba-de498839968e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-333a2ebf-8a37-43ed-92ba-de498839968e"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b169885a-9752-472f-a958-d6ebdf8cb2c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b169885a-9752-472f-a958-d6ebdf8cb2c7
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b169885a-9752-472f-a958-d6ebdf8cb2c7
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

## 102. POST /v1/auth/token

```text
#102 POST http://localhost:7070/v1/auth/token
correlation: qa-75a4fda5-d47b-4f2a-8359-95b38a598314

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a4fda5-d47b-4f2a-8359-95b38a598314
Content-Type: application/json

--- request body ---
{"handle":"qa-1d243abc258f","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75a4fda5-d47b-4f2a-8359-95b38a598314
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75a4fda5-d47b-4f2a-8359-95b38a598314"}
```
