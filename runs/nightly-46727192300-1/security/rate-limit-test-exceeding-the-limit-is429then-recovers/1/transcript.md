# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 84 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 79 | `qa-a6c7fbdd-80be-4a6e-8a60-e8fc5fe3850b` |
| 2 | `POST /v1/auth/token` | 200 | 73 | `qa-69964d0b-5e20-4daf-9cc3-b7d99069fa30` |
| 3 | `GET /v1/accounts/me` | 200 | 29 | `qa-cd3d1521-02e1-4f5a-b13f-f28e788af30c` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-93b335a5-9919-40aa-8778-97c5403081aa` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-907c0db3-ebd8-420f-9cd8-81241f11a235` |
| 6 | `GET /v1/accounts/me` | 200 | 7 | `qa-16397860-0263-4180-85dc-2fc64a7bf1f4` |
| 7 | `GET /v1/accounts/me` | 200 | 10 | `qa-133ecab3-61a4-47a2-b287-1debe61f6f3a` |
| 8 | `GET /v1/accounts/me` | 200 | 6 | `qa-c8e1adfb-b41a-41b4-b6d1-7276d28d3077` |
| 9 | `GET /v1/accounts/me` | 200 | 16 | `qa-e25c16a6-2b08-4e50-b3ba-97189ee5eab4` |
| 10 | `GET /v1/accounts/me` | 200 | 28 | `qa-3c1223fd-abe5-498a-a87b-39f44c785f37` |
| 11 | `GET /v1/accounts/me` | 200 | 14 | `qa-34953074-b444-4300-9497-343cbbfc02c5` |
| 12 | `GET /v1/accounts/me` | 200 | 20 | `qa-f257f210-e842-426f-a525-cf20eaea19a0` |
| 13 | `GET /v1/accounts/me` | 200 | 11 | `qa-32fbe181-b00a-400a-b4d3-55ef902b31fa` |
| 14 | `GET /v1/accounts/me` | 200 | 7 | `qa-fadb4ae5-bdea-4b51-950e-5e6e9bf10ddd` |
| 15 | `GET /v1/accounts/me` | 200 | 13 | `qa-0f602c1c-b72b-48bb-9531-8e3d068aa6f4` |
| 16 | `GET /v1/accounts/me` | 200 | 7 | `qa-99cd3b9a-368e-4c0b-b5b6-7c922e5f923e` |
| 17 | `GET /v1/accounts/me` | 200 | 5 | `qa-9c796ff5-9323-42d2-a13a-0e5a5e1e7d0a` |
| 18 | `GET /v1/accounts/me` | 200 | 5 | `qa-0d77cdee-7efd-4c24-b847-756643c121a0` |
| 19 | `GET /v1/accounts/me` | 200 | 5 | `qa-4945b7f4-640d-4631-9e33-c0083cbc10bf` |
| 20 | `GET /v1/accounts/me` | 200 | 5 | `qa-736b4f17-2d04-4412-9ff4-1f874cf0b5bd` |
| 21 | `GET /v1/accounts/me` | 200 | 5 | `qa-7b0029e3-27e6-4ae3-a96b-d6642023c633` |
| 22 | `GET /v1/accounts/me` | 200 | 4 | `qa-5011c984-e862-429d-ba2a-073ab3b446c5` |
| 23 | `GET /v1/accounts/me` | 200 | 5 | `qa-4cc924c6-cb19-4e11-9268-d435805de26a` |
| 24 | `GET /v1/accounts/me` | 200 | 4 | `qa-2788639d-35ae-410c-bb73-f4f4f7b12469` |
| 25 | `GET /v1/accounts/me` | 200 | 6 | `qa-15b1ac2b-6e2c-44dc-9687-c92e544030ee` |
| 26 | `GET /v1/accounts/me` | 200 | 4 | `qa-d985251c-c4a2-496c-9356-5c8b329a07be` |
| 27 | `GET /v1/accounts/me` | 200 | 5 | `qa-5579a849-88ea-4839-a90c-53bddb6615b6` |
| 28 | `GET /v1/accounts/me` | 200 | 4 | `qa-581db14a-3776-4b17-8a1b-0d3d69aa2658` |
| 29 | `GET /v1/accounts/me` | 200 | 8 | `qa-6b123212-6a2d-42d8-bfdb-7fe512a91548` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-92cecdfc-a845-4d24-a6bd-4c9f66061635` |
| 31 | `GET /v1/accounts/me` | 200 | 4 | `qa-5640ab79-e566-4616-9e09-f95e3e17552f` |
| 32 | `GET /v1/accounts/me` | 200 | 3 | `qa-2d3f3038-8b11-4e1b-9c1c-01d7b5b859c7` |
| 33 | `GET /v1/accounts/me` | 200 | 4 | `qa-600d8039-4deb-49d3-ac3f-6509bd845496` |
| 34 | `GET /v1/accounts/me` | 200 | 4 | `qa-7fddb9b1-41a0-464f-a999-95532e0d9ab7` |
| 35 | `GET /v1/accounts/me` | 200 | 3 | `qa-71fb0df3-f7c8-42f9-8968-cbeae1b21702` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-490eb086-5c67-4b57-8bd9-72f2aabcbb6c` |
| 37 | `GET /v1/accounts/me` | 200 | 5 | `qa-0bc03958-a5cd-44b2-9214-1084c386e57c` |
| 38 | `GET /v1/accounts/me` | 200 | 16 | `qa-d276a7e1-8d83-414c-8cb5-c45d863364ba` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-cbb49724-8263-44e2-9792-d7cea791f1f6` |
| 40 | `GET /v1/accounts/me` | 200 | 3 | `qa-4bde19c7-dbae-4093-8123-a097e8b8dfc1` |
| 41 | `GET /v1/accounts/me` | 200 | 3 | `qa-43f08367-580d-492e-b86b-6009932553f0` |
| 42 | `GET /v1/accounts/me` | 200 | 3 | `qa-11187d55-a6f8-49dd-bd06-c6b36bfd2524` |
| 43 | `GET /v1/accounts/me` | 200 | 3 | `qa-8fa38565-50b4-4305-89a5-4f1954a5eb1b` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-947c291b-c872-42dc-9905-8283880ecb97` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-c91f2770-c39f-425b-9b1b-f6986782683b` |
| 46 | `GET /v1/accounts/me` | 200 | 3 | `qa-16079820-771b-439b-a58b-d136185086c3` |
| 47 | `GET /v1/accounts/me` | 200 | 3 | `qa-719d45a3-61c9-4b2b-8e3c-f8dd3e4daef7` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-7b3ab0b6-0a0e-479c-adbf-c922b881dd30` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-db9504ef-e9e4-4b77-a669-fc8b7c033d67` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-fb39f029-dd49-442f-9a2e-130b3e979b70` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-bf83c416-2fc5-40d7-b5b6-d1c73eca40f0` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-cae5949a-c3c5-4081-bc1c-e04f56d1d7b1` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-d14d223d-b800-4626-9e3a-890f1a6b25d4` |
| 54 | `GET /v1/accounts/me` | 200 | 3 | `qa-33b42143-37f0-43b8-8951-f6423efe0a08` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-904e8ced-448b-43df-9656-b834beeb711e` |
| 56 | `GET /v1/accounts/me` | 200 | 3 | `qa-ec35303d-3b4b-4bce-95ca-3f3f2fd23f08` |
| 57 | `GET /v1/accounts/me` | 200 | 3 | `qa-655fedd9-a79f-454d-a0bb-adaa095bf8f3` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-7aa708c9-db8a-4aa2-9bed-e523ca19c31d` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-21672390-6378-4c41-afe3-69eafee5ea29` |
| 60 | `GET /v1/accounts/me` | 200 | 3 | `qa-546c8c95-1626-470f-813e-61709b675ed1` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-30ad7e31-8e0e-4ff2-b24a-b65a5e0d4dfe` |
| 62 | `GET /v1/accounts/me` | 200 | 2 | `qa-277d102b-a348-49d6-a2d5-d1e1db63a25a` |
| 63 | `GET /v1/accounts/me` | 429 | 2 | `qa-2e7d73f7-7605-41d5-8120-091d34d6087a` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-f7163f95-3a9b-4f23-97c3-19c765eb13d3` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-adb8cd54-863f-4361-becc-a9206f2d4193` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-e9e7d61b-c559-4c0c-824b-c3045e88a1e1` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-2bd43492-9e76-4a54-af14-0d187b73ccba` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-0e923025-107a-4082-bfa6-fc5830c91b33` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-5c06716b-3fcf-4b63-96b2-8b5025990417` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-b969590f-a351-40b7-bb98-be1085f6b707` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-35bcc7b7-079e-46cd-857f-d6087642995c` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-821d171b-9b61-40a6-9e57-d13b83845a9b` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-cdc6e405-6e92-4570-8abd-68309a0b4c37` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-8ef571d9-7248-4f01-b067-171d7bead5f9` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-a096aba4-a2eb-40cc-9548-bb4d64237f81` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-c5279235-8fc9-43d3-ad7b-6c162eba7889` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-bdb14f76-2c5b-4922-a3c8-8fe187f362b8` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-294ae5fe-5a1a-4c73-9a47-bd82d39bd4cf` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-c25f0d18-6c26-4cbc-9d0c-5c954d4af4e1` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-426b8296-2e5e-464b-9d4e-8b2a55dcf9a9` |
| 81 | `GET /v1/accounts/me` | 429 | 4 | `qa-97a3dc46-1937-480c-a631-eb555677ad61` |
| 82 | `GET /v1/accounts/me` | 200 | 4 | `qa-e405be18-c94f-4800-b1d6-4188d8163ffc` |
| 83 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-70dcb537-00fa-4c42-8b4c-8974eeb1e434` |
| 84 | `POST /v1/auth/token` | 401 | 3 | `qa-25f55deb-d3ee-4725-a463-5992568879b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a6c7fbdd-80be-4a6e-8a60-e8fc5fe3850b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6c7fbdd-80be-4a6e-8a60-e8fc5fe3850b
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6c7fbdd-80be-4a6e-8a60-e8fc5fe3850b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-3ac73a8b358a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-69964d0b-5e20-4daf-9cc3-b7d99069fa30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69964d0b-5e20-4daf-9cc3-b7d99069fa30
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac73a8b358a","password":"****"}

--- response: 200 in 73 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-69964d0b-5e20-4daf-9cc3-b7d99069fa30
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd3d1521-02e1-4f5a-b13f-f28e788af30c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3d1521-02e1-4f5a-b13f-f28e788af30c
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3d1521-02e1-4f5a-b13f-f28e788af30c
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-93b335a5-9919-40aa-8778-97c5403081aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93b335a5-9919-40aa-8778-97c5403081aa
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-93b335a5-9919-40aa-8778-97c5403081aa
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-907c0db3-ebd8-420f-9cd8-81241f11a235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-907c0db3-ebd8-420f-9cd8-81241f11a235
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-907c0db3-ebd8-420f-9cd8-81241f11a235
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-16397860-0263-4180-85dc-2fc64a7bf1f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16397860-0263-4180-85dc-2fc64a7bf1f4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-16397860-0263-4180-85dc-2fc64a7bf1f4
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-133ecab3-61a4-47a2-b287-1debe61f6f3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-133ecab3-61a4-47a2-b287-1debe61f6f3a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-133ecab3-61a4-47a2-b287-1debe61f6f3a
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8e1adfb-b41a-41b4-b6d1-7276d28d3077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8e1adfb-b41a-41b4-b6d1-7276d28d3077
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8e1adfb-b41a-41b4-b6d1-7276d28d3077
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-e25c16a6-2b08-4e50-b3ba-97189ee5eab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e25c16a6-2b08-4e50-b3ba-97189ee5eab4
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-e25c16a6-2b08-4e50-b3ba-97189ee5eab4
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c1223fd-abe5-498a-a87b-39f44c785f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c1223fd-abe5-498a-a87b-39f44c785f37
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c1223fd-abe5-498a-a87b-39f44c785f37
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-34953074-b444-4300-9497-343cbbfc02c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34953074-b444-4300-9497-343cbbfc02c5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-34953074-b444-4300-9497-343cbbfc02c5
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-f257f210-e842-426f-a525-cf20eaea19a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f257f210-e842-426f-a525-cf20eaea19a0
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-f257f210-e842-426f-a525-cf20eaea19a0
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-32fbe181-b00a-400a-b4d3-55ef902b31fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32fbe181-b00a-400a-b4d3-55ef902b31fa
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-32fbe181-b00a-400a-b4d3-55ef902b31fa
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-fadb4ae5-bdea-4b51-950e-5e6e9bf10ddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fadb4ae5-bdea-4b51-950e-5e6e9bf10ddd
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-fadb4ae5-bdea-4b51-950e-5e6e9bf10ddd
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f602c1c-b72b-48bb-9531-8e3d068aa6f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f602c1c-b72b-48bb-9531-8e3d068aa6f4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f602c1c-b72b-48bb-9531-8e3d068aa6f4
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-99cd3b9a-368e-4c0b-b5b6-7c922e5f923e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99cd3b9a-368e-4c0b-b5b6-7c922e5f923e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-99cd3b9a-368e-4c0b-b5b6-7c922e5f923e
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c796ff5-9323-42d2-a13a-0e5a5e1e7d0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c796ff5-9323-42d2-a13a-0e5a5e1e7d0a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c796ff5-9323-42d2-a13a-0e5a5e1e7d0a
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d77cdee-7efd-4c24-b847-756643c121a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d77cdee-7efd-4c24-b847-756643c121a0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d77cdee-7efd-4c24-b847-756643c121a0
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-4945b7f4-640d-4631-9e33-c0083cbc10bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4945b7f4-640d-4631-9e33-c0083cbc10bf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4945b7f4-640d-4631-9e33-c0083cbc10bf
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-736b4f17-2d04-4412-9ff4-1f874cf0b5bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-736b4f17-2d04-4412-9ff4-1f874cf0b5bd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-736b4f17-2d04-4412-9ff4-1f874cf0b5bd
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b0029e3-27e6-4ae3-a96b-d6642023c633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b0029e3-27e6-4ae3-a96b-d6642023c633
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b0029e3-27e6-4ae3-a96b-d6642023c633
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-5011c984-e862-429d-ba2a-073ab3b446c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5011c984-e862-429d-ba2a-073ab3b446c5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5011c984-e862-429d-ba2a-073ab3b446c5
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cc924c6-cb19-4e11-9268-d435805de26a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cc924c6-cb19-4e11-9268-d435805de26a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cc924c6-cb19-4e11-9268-d435805de26a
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-2788639d-35ae-410c-bb73-f4f4f7b12469

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2788639d-35ae-410c-bb73-f4f4f7b12469
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-2788639d-35ae-410c-bb73-f4f4f7b12469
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-15b1ac2b-6e2c-44dc-9687-c92e544030ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b1ac2b-6e2c-44dc-9687-c92e544030ee
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-15b1ac2b-6e2c-44dc-9687-c92e544030ee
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-d985251c-c4a2-496c-9356-5c8b329a07be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d985251c-c4a2-496c-9356-5c8b329a07be
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d985251c-c4a2-496c-9356-5c8b329a07be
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-5579a849-88ea-4839-a90c-53bddb6615b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5579a849-88ea-4839-a90c-53bddb6615b6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5579a849-88ea-4839-a90c-53bddb6615b6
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-581db14a-3776-4b17-8a1b-0d3d69aa2658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-581db14a-3776-4b17-8a1b-0d3d69aa2658
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-581db14a-3776-4b17-8a1b-0d3d69aa2658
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b123212-6a2d-42d8-bfdb-7fe512a91548

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b123212-6a2d-42d8-bfdb-7fe512a91548
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b123212-6a2d-42d8-bfdb-7fe512a91548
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-92cecdfc-a845-4d24-a6bd-4c9f66061635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92cecdfc-a845-4d24-a6bd-4c9f66061635
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-92cecdfc-a845-4d24-a6bd-4c9f66061635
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-5640ab79-e566-4616-9e09-f95e3e17552f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5640ab79-e566-4616-9e09-f95e3e17552f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5640ab79-e566-4616-9e09-f95e3e17552f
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d3f3038-8b11-4e1b-9c1c-01d7b5b859c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d3f3038-8b11-4e1b-9c1c-01d7b5b859c7
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d3f3038-8b11-4e1b-9c1c-01d7b5b859c7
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-600d8039-4deb-49d3-ac3f-6509bd845496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-600d8039-4deb-49d3-ac3f-6509bd845496
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-600d8039-4deb-49d3-ac3f-6509bd845496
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-7fddb9b1-41a0-464f-a999-95532e0d9ab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fddb9b1-41a0-464f-a999-95532e0d9ab7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fddb9b1-41a0-464f-a999-95532e0d9ab7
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-71fb0df3-f7c8-42f9-8968-cbeae1b21702

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71fb0df3-f7c8-42f9-8968-cbeae1b21702
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-71fb0df3-f7c8-42f9-8968-cbeae1b21702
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-490eb086-5c67-4b57-8bd9-72f2aabcbb6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-490eb086-5c67-4b57-8bd9-72f2aabcbb6c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-490eb086-5c67-4b57-8bd9-72f2aabcbb6c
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bc03958-a5cd-44b2-9214-1084c386e57c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bc03958-a5cd-44b2-9214-1084c386e57c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bc03958-a5cd-44b2-9214-1084c386e57c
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-d276a7e1-8d83-414c-8cb5-c45d863364ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d276a7e1-8d83-414c-8cb5-c45d863364ba
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d276a7e1-8d83-414c-8cb5-c45d863364ba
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-cbb49724-8263-44e2-9792-d7cea791f1f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbb49724-8263-44e2-9792-d7cea791f1f6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbb49724-8263-44e2-9792-d7cea791f1f6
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-4bde19c7-dbae-4093-8123-a097e8b8dfc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bde19c7-dbae-4093-8123-a097e8b8dfc1
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bde19c7-dbae-4093-8123-a097e8b8dfc1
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-43f08367-580d-492e-b86b-6009932553f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43f08367-580d-492e-b86b-6009932553f0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-43f08367-580d-492e-b86b-6009932553f0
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-11187d55-a6f8-49dd-bd06-c6b36bfd2524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11187d55-a6f8-49dd-bd06-c6b36bfd2524
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-11187d55-a6f8-49dd-bd06-c6b36bfd2524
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-8fa38565-50b4-4305-89a5-4f1954a5eb1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fa38565-50b4-4305-89a5-4f1954a5eb1b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fa38565-50b4-4305-89a5-4f1954a5eb1b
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-947c291b-c872-42dc-9905-8283880ecb97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-947c291b-c872-42dc-9905-8283880ecb97
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-947c291b-c872-42dc-9905-8283880ecb97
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-c91f2770-c39f-425b-9b1b-f6986782683b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c91f2770-c39f-425b-9b1b-f6986782683b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-c91f2770-c39f-425b-9b1b-f6986782683b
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-16079820-771b-439b-a58b-d136185086c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16079820-771b-439b-a58b-d136185086c3
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-16079820-771b-439b-a58b-d136185086c3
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-719d45a3-61c9-4b2b-8e3c-f8dd3e4daef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719d45a3-61c9-4b2b-8e3c-f8dd3e4daef7
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-719d45a3-61c9-4b2b-8e3c-f8dd3e4daef7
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b3ab0b6-0a0e-479c-adbf-c922b881dd30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b3ab0b6-0a0e-479c-adbf-c922b881dd30
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b3ab0b6-0a0e-479c-adbf-c922b881dd30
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-db9504ef-e9e4-4b77-a669-fc8b7c033d67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db9504ef-e9e4-4b77-a669-fc8b7c033d67
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-db9504ef-e9e4-4b77-a669-fc8b7c033d67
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb39f029-dd49-442f-9a2e-130b3e979b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb39f029-dd49-442f-9a2e-130b3e979b70
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb39f029-dd49-442f-9a2e-130b3e979b70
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf83c416-2fc5-40d7-b5b6-d1c73eca40f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf83c416-2fc5-40d7-b5b6-d1c73eca40f0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf83c416-2fc5-40d7-b5b6-d1c73eca40f0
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-cae5949a-c3c5-4081-bc1c-e04f56d1d7b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae5949a-c3c5-4081-bc1c-e04f56d1d7b1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae5949a-c3c5-4081-bc1c-e04f56d1d7b1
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-d14d223d-b800-4626-9e3a-890f1a6b25d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d14d223d-b800-4626-9e3a-890f1a6b25d4
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d14d223d-b800-4626-9e3a-890f1a6b25d4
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-33b42143-37f0-43b8-8951-f6423efe0a08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33b42143-37f0-43b8-8951-f6423efe0a08
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-33b42143-37f0-43b8-8951-f6423efe0a08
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-904e8ced-448b-43df-9656-b834beeb711e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-904e8ced-448b-43df-9656-b834beeb711e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-904e8ced-448b-43df-9656-b834beeb711e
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec35303d-3b4b-4bce-95ca-3f3f2fd23f08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec35303d-3b4b-4bce-95ca-3f3f2fd23f08
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec35303d-3b4b-4bce-95ca-3f3f2fd23f08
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-655fedd9-a79f-454d-a0bb-adaa095bf8f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655fedd9-a79f-454d-a0bb-adaa095bf8f3
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-655fedd9-a79f-454d-a0bb-adaa095bf8f3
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-7aa708c9-db8a-4aa2-9bed-e523ca19c31d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aa708c9-db8a-4aa2-9bed-e523ca19c31d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aa708c9-db8a-4aa2-9bed-e523ca19c31d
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-21672390-6378-4c41-afe3-69eafee5ea29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21672390-6378-4c41-afe3-69eafee5ea29
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-21672390-6378-4c41-afe3-69eafee5ea29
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-546c8c95-1626-470f-813e-61709b675ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-546c8c95-1626-470f-813e-61709b675ed1
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-546c8c95-1626-470f-813e-61709b675ed1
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-30ad7e31-8e0e-4ff2-b24a-b65a5e0d4dfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ad7e31-8e0e-4ff2-b24a-b65a5e0d4dfe
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-30ad7e31-8e0e-4ff2-b24a-b65a5e0d4dfe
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-277d102b-a348-49d6-a2d5-d1e1db63a25a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-277d102b-a348-49d6-a2d5-d1e1db63a25a
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-277d102b-a348-49d6-a2d5-d1e1db63a25a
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e7d73f7-7605-41d5-8120-091d34d6087a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e7d73f7-7605-41d5-8120-091d34d6087a
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e7d73f7-7605-41d5-8120-091d34d6087a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2e7d73f7-7605-41d5-8120-091d34d6087a"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7163f95-3a9b-4f23-97c3-19c765eb13d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7163f95-3a9b-4f23-97c3-19c765eb13d3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7163f95-3a9b-4f23-97c3-19c765eb13d3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f7163f95-3a9b-4f23-97c3-19c765eb13d3"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-adb8cd54-863f-4361-becc-a9206f2d4193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adb8cd54-863f-4361-becc-a9206f2d4193
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adb8cd54-863f-4361-becc-a9206f2d4193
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-adb8cd54-863f-4361-becc-a9206f2d4193"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9e7d61b-c559-4c0c-824b-c3045e88a1e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e7d61b-c559-4c0c-824b-c3045e88a1e1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9e7d61b-c559-4c0c-824b-c3045e88a1e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e9e7d61b-c559-4c0c-824b-c3045e88a1e1"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bd43492-9e76-4a54-af14-0d187b73ccba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bd43492-9e76-4a54-af14-0d187b73ccba
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bd43492-9e76-4a54-af14-0d187b73ccba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2bd43492-9e76-4a54-af14-0d187b73ccba"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e923025-107a-4082-bfa6-fc5830c91b33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e923025-107a-4082-bfa6-fc5830c91b33
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e923025-107a-4082-bfa6-fc5830c91b33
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0e923025-107a-4082-bfa6-fc5830c91b33"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c06716b-3fcf-4b63-96b2-8b5025990417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c06716b-3fcf-4b63-96b2-8b5025990417
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c06716b-3fcf-4b63-96b2-8b5025990417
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5c06716b-3fcf-4b63-96b2-8b5025990417"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-b969590f-a351-40b7-bb98-be1085f6b707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b969590f-a351-40b7-bb98-be1085f6b707
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b969590f-a351-40b7-bb98-be1085f6b707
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b969590f-a351-40b7-bb98-be1085f6b707"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-35bcc7b7-079e-46cd-857f-d6087642995c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35bcc7b7-079e-46cd-857f-d6087642995c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35bcc7b7-079e-46cd-857f-d6087642995c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-35bcc7b7-079e-46cd-857f-d6087642995c"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-821d171b-9b61-40a6-9e57-d13b83845a9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-821d171b-9b61-40a6-9e57-d13b83845a9b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-821d171b-9b61-40a6-9e57-d13b83845a9b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-821d171b-9b61-40a6-9e57-d13b83845a9b"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-cdc6e405-6e92-4570-8abd-68309a0b4c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdc6e405-6e92-4570-8abd-68309a0b4c37
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdc6e405-6e92-4570-8abd-68309a0b4c37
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cdc6e405-6e92-4570-8abd-68309a0b4c37"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ef571d9-7248-4f01-b067-171d7bead5f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef571d9-7248-4f01-b067-171d7bead5f9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ef571d9-7248-4f01-b067-171d7bead5f9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8ef571d9-7248-4f01-b067-171d7bead5f9"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-a096aba4-a2eb-40cc-9548-bb4d64237f81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a096aba4-a2eb-40cc-9548-bb4d64237f81
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a096aba4-a2eb-40cc-9548-bb4d64237f81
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a096aba4-a2eb-40cc-9548-bb4d64237f81"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5279235-8fc9-43d3-ad7b-6c162eba7889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5279235-8fc9-43d3-ad7b-6c162eba7889
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5279235-8fc9-43d3-ad7b-6c162eba7889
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c5279235-8fc9-43d3-ad7b-6c162eba7889"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-bdb14f76-2c5b-4922-a3c8-8fe187f362b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdb14f76-2c5b-4922-a3c8-8fe187f362b8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdb14f76-2c5b-4922-a3c8-8fe187f362b8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bdb14f76-2c5b-4922-a3c8-8fe187f362b8"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-294ae5fe-5a1a-4c73-9a47-bd82d39bd4cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-294ae5fe-5a1a-4c73-9a47-bd82d39bd4cf
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-294ae5fe-5a1a-4c73-9a47-bd82d39bd4cf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-294ae5fe-5a1a-4c73-9a47-bd82d39bd4cf"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-c25f0d18-6c26-4cbc-9d0c-5c954d4af4e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25f0d18-6c26-4cbc-9d0c-5c954d4af4e1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c25f0d18-6c26-4cbc-9d0c-5c954d4af4e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c25f0d18-6c26-4cbc-9d0c-5c954d4af4e1"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-426b8296-2e5e-464b-9d4e-8b2a55dcf9a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426b8296-2e5e-464b-9d4e-8b2a55dcf9a9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-426b8296-2e5e-464b-9d4e-8b2a55dcf9a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-426b8296-2e5e-464b-9d4e-8b2a55dcf9a9"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-97a3dc46-1937-480c-a631-eb555677ad61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97a3dc46-1937-480c-a631-eb555677ad61
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97a3dc46-1937-480c-a631-eb555677ad61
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-97a3dc46-1937-480c-a631-eb555677ad61"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-e405be18-c94f-4800-b1d6-4188d8163ffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e405be18-c94f-4800-b1d6-4188d8163ffc
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e405be18-c94f-4800-b1d6-4188d8163ffc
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

{"id":"acc_8d2e3919-6b70-4e08-bbb4-9a1d259d0826","handle":"qa-3ac73a8b358a","displayName":"QA 3ac73a8b358a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.408448941Z"}
```

## 83. DELETE /v1/accounts/me

```text
#83 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70dcb537-00fa-4c42-8b4c-8974eeb1e434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70dcb537-00fa-4c42-8b4c-8974eeb1e434
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70dcb537-00fa-4c42-8b4c-8974eeb1e434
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

## 84. POST /v1/auth/token

```text
#84 POST http://localhost:7070/v1/auth/token
correlation: qa-25f55deb-d3ee-4725-a463-5992568879b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25f55deb-d3ee-4725-a463-5992568879b9
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac73a8b358a","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25f55deb-d3ee-4725-a463-5992568879b9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25f55deb-d3ee-4725-a463-5992568879b9"}
```
