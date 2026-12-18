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
| 1 | `POST /v1/accounts` | 201 | 349 | `qa-f8e3d3bc-3a64-463b-ba2c-2808c0c51e8c` |
| 2 | `POST /v1/auth/token` | 200 | 80 | `qa-13ef5615-1214-4e30-aef4-84c96f4d45ea` |
| 3 | `GET /v1/accounts/me` | 200 | 92 | `qa-d02768cb-1a10-4add-b047-354992c3c722` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-e58f0287-86ec-41b4-98c6-8fbd3997bc93` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-88587d13-9471-4f8a-937e-b11a71195176` |
| 6 | `GET /v1/accounts/me` | 200 | 15 | `qa-75ac99c4-4995-45b8-a395-0f4193f4c4c3` |
| 7 | `GET /v1/accounts/me` | 200 | 12 | `qa-eb47c87a-373c-454f-b8e1-187ed452a078` |
| 8 | `GET /v1/accounts/me` | 200 | 16 | `qa-f519111b-8cf8-4b77-833a-32586baa1738` |
| 9 | `GET /v1/accounts/me` | 200 | 10 | `qa-868ca91e-00e5-4944-ba24-6866502611bc` |
| 10 | `GET /v1/accounts/me` | 200 | 19 | `qa-18bdabce-02c7-48f8-8009-479001308205` |
| 11 | `GET /v1/accounts/me` | 200 | 8 | `qa-5662e77b-391d-41fb-ac06-a27ec4002a01` |
| 12 | `GET /v1/accounts/me` | 200 | 13 | `qa-9e4405dc-1e63-444d-a3c5-d5eed7e9afd7` |
| 13 | `GET /v1/accounts/me` | 200 | 8 | `qa-7d35b011-e31d-4d58-93bd-617774672535` |
| 14 | `GET /v1/accounts/me` | 200 | 14 | `qa-704a7e96-ae5f-4a40-8960-9732e2f2fce9` |
| 15 | `GET /v1/accounts/me` | 200 | 16 | `qa-22ddd174-5858-45d2-9297-f7b7e15e9d68` |
| 16 | `GET /v1/accounts/me` | 200 | 8 | `qa-24f15465-1cbb-42a0-9b6e-ba0d92acfb2c` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-86987e07-46cb-47af-b8df-cf5e8a4603f0` |
| 18 | `GET /v1/accounts/me` | 200 | 15 | `qa-68530671-ce12-483c-a522-ce9159a2bd8f` |
| 19 | `GET /v1/accounts/me` | 200 | 7 | `qa-80b22b3c-c16f-4a25-b9fe-b67b66be1eb0` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-3f952156-08d3-4f17-93f4-f2bd41938984` |
| 21 | `GET /v1/accounts/me` | 200 | 18 | `qa-9792e5b6-2850-4100-b227-6f7df593c756` |
| 22 | `GET /v1/accounts/me` | 200 | 12 | `qa-d77e3ccc-a93a-453e-b069-42f3d326cfd8` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-b7d49e50-015f-4e7f-b7bf-45feaba8350d` |
| 24 | `GET /v1/accounts/me` | 200 | 7 | `qa-da16955a-6e69-4062-91d6-7de2bea40568` |
| 25 | `GET /v1/accounts/me` | 200 | 8 | `qa-15e8fed2-75bf-4260-9f37-6e88c051a51e` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-01f48482-f305-4258-92a9-c51b4a05e544` |
| 27 | `GET /v1/accounts/me` | 200 | 6 | `qa-0453b1bb-da16-4d81-bad1-4d4fda505a73` |
| 28 | `GET /v1/accounts/me` | 200 | 10 | `qa-f8d84fc2-9736-438c-9dd8-6eff9d73dbf8` |
| 29 | `GET /v1/accounts/me` | 200 | 9 | `qa-1f08d15c-6db7-45c4-b71a-96235011ff22` |
| 30 | `GET /v1/accounts/me` | 200 | 11 | `qa-71f19e6a-88e0-492e-bb5d-565b702f7989` |
| 31 | `GET /v1/accounts/me` | 200 | 8 | `qa-622d1b4f-248a-4d53-af49-dd111594fab8` |
| 32 | `GET /v1/accounts/me` | 200 | 10 | `qa-e093f486-7d74-46ce-a546-05f428eea073` |
| 33 | `GET /v1/accounts/me` | 200 | 6 | `qa-7c7a9b3e-804a-4bac-8df7-37788ae4f2ef` |
| 34 | `GET /v1/accounts/me` | 200 | 7 | `qa-72f9def6-48b6-4070-83df-e2aaa78bd889` |
| 35 | `GET /v1/accounts/me` | 200 | 5 | `qa-e35e70e1-d3c2-44be-8faf-88ff17296e01` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-0abb8048-033e-4819-a767-d93a1be3bc22` |
| 37 | `GET /v1/accounts/me` | 200 | 5 | `qa-f2dd3ff6-d3ce-40f4-a00f-fd72c9e2c3fc` |
| 38 | `GET /v1/accounts/me` | 200 | 4 | `qa-98b4b522-0fa1-494c-96e2-677ee56db197` |
| 39 | `GET /v1/accounts/me` | 200 | 8 | `qa-16c7e272-0129-4c0f-9419-d0de2ec9c215` |
| 40 | `GET /v1/accounts/me` | 200 | 5 | `qa-7c6c95a2-8087-4185-9aee-5ead2efbe9e6` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-bf47202f-028f-4f06-a4b0-3fc334d57959` |
| 42 | `GET /v1/accounts/me` | 200 | 5 | `qa-f629a039-8e8c-4a9d-af23-e4a283698e33` |
| 43 | `GET /v1/accounts/me` | 200 | 8 | `qa-c639136b-de1d-4322-8caa-542af8b75065` |
| 44 | `GET /v1/accounts/me` | 200 | 7 | `qa-87713857-a18a-464f-a642-b864172f09c2` |
| 45 | `GET /v1/accounts/me` | 200 | 8 | `qa-0f6ea8a6-d4dc-4517-8c05-252c2204c48d` |
| 46 | `GET /v1/accounts/me` | 200 | 5 | `qa-ae28c00d-4b8d-4707-8011-2d2a16040db1` |
| 47 | `GET /v1/accounts/me` | 200 | 9 | `qa-e73af239-b03f-4b91-bff5-dda4384c1188` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-64574e6e-16db-4727-bf8f-d0dddee3d052` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-c9d13d05-d564-4739-9d2f-9ec9890edd4a` |
| 50 | `GET /v1/accounts/me` | 200 | 8 | `qa-b385a304-a552-4b36-9c2b-03673f8d2a4f` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-6a087efa-a0c9-4a93-8cd8-fd8dc5cc6e3b` |
| 52 | `GET /v1/accounts/me` | 200 | 5 | `qa-bc6b0d26-f0f6-4998-a5a5-2bc3d499d04c` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-32021c8e-3d1d-41a7-90a2-2a72ff7ac79d` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-acc82566-d0d9-4b72-b2fe-6bda35ee2800` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-20c6c76a-9ad4-4c38-bfe2-03efeb5f00d8` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-e235f12d-79e6-443d-94b5-b1ad53fc97b6` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-de2db17d-bb27-466b-809c-6c837b8d1a30` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-54d3c780-bdbc-4d2b-aa34-f3c3eb45fa34` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-e5abf61a-3a6f-4d75-bef7-9876051de27e` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-2ff4faff-73c5-4295-8329-318adecba222` |
| 61 | `GET /v1/accounts/me` | 200 | 8 | `qa-71691d34-0bfa-47a2-b3ec-cb447c8e8123` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-15b3182c-5a30-4efd-87fa-85678f16e70a` |
| 63 | `GET /v1/accounts/me` | 429 | 4 | `qa-d9a48e5d-fd87-497c-9040-2d5ba2088837` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-d13049b4-95c9-4b5b-b80f-9497d0ae5e83` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-85c26bcd-f7a7-48da-9a10-325764bc6253` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-c8cbb7f7-b054-4f03-b342-d6b95a0bba8b` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-6bf0c46e-5d7b-4520-a37f-05d8c0467457` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-0d2f89be-ee43-4c10-bd05-82f4e03a5e72` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-a204b927-75fe-47bf-a7f4-1d2e4e24207d` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-5ed14017-3d07-45da-9da8-9fba1109b3b8` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-857397d0-56e8-4a7f-aa7a-33b4dc46f64d` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-25601efe-7e0d-4347-b1f5-21d1cb0cc4fa` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-2bcc43e8-7a46-497a-8c98-7756c8ddc774` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-4e0bd17c-9562-4b93-90e0-13c852b9645b` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-2625cb06-00b8-4d71-adbf-b49dd42c0fd2` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-2727eb21-48e5-4f14-aa97-46393cdfd6cd` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-b49b353d-efd9-4dbc-80db-2695cf59ea19` |
| 78 | `GET /v1/accounts/me` | 429 | 6 | `qa-c40ac1d1-cd82-4788-91c5-7ef6b69a95b0` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-ba461e66-401b-4e8d-838b-aadb98b42189` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-72ae5273-5385-448d-923b-28cdfc8891a6` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-80162a40-12f2-4b81-9cba-96f9a27de851` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-1def2bd4-ba03-4c1c-bc71-df83fb486b88` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-263ff5ae-ddf7-45b0-88dd-a9e03d81d555` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f8e3d3bc-3a64-463b-ba2c-2808c0c51e8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8e3d3bc-3a64-463b-ba2c-2808c0c51e8c
Content-Type: application/json

--- request body ---
{"handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","password":"****","region":"eu"}

--- response: 201 in 349 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8e3d3bc-3a64-463b-ba2c-2808c0c51e8c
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
Location: /v1/accounts/qa-ba2e9bc1d0a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-13ef5615-1214-4e30-aef4-84c96f4d45ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ef5615-1214-4e30-aef4-84c96f4d45ea
Content-Type: application/json

--- request body ---
{"handle":"qa-ba2e9bc1d0a9","password":"****"}

--- response: 200 in 80 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-13ef5615-1214-4e30-aef4-84c96f4d45ea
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d02768cb-1a10-4add-b047-354992c3c722

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d02768cb-1a10-4add-b047-354992c3c722
Content-Type: application/json

--- response: 200 in 92 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d02768cb-1a10-4add-b047-354992c3c722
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e58f0287-86ec-41b4-98c6-8fbd3997bc93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e58f0287-86ec-41b4-98c6-8fbd3997bc93
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e58f0287-86ec-41b4-98c6-8fbd3997bc93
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-88587d13-9471-4f8a-937e-b11a71195176

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88587d13-9471-4f8a-937e-b11a71195176
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-88587d13-9471-4f8a-937e-b11a71195176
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-75ac99c4-4995-45b8-a395-0f4193f4c4c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75ac99c4-4995-45b8-a395-0f4193f4c4c3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-75ac99c4-4995-45b8-a395-0f4193f4c4c3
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb47c87a-373c-454f-b8e1-187ed452a078

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb47c87a-373c-454f-b8e1-187ed452a078
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb47c87a-373c-454f-b8e1-187ed452a078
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-f519111b-8cf8-4b77-833a-32586baa1738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f519111b-8cf8-4b77-833a-32586baa1738
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f519111b-8cf8-4b77-833a-32586baa1738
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-868ca91e-00e5-4944-ba24-6866502611bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-868ca91e-00e5-4944-ba24-6866502611bc
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-868ca91e-00e5-4944-ba24-6866502611bc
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-18bdabce-02c7-48f8-8009-479001308205

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18bdabce-02c7-48f8-8009-479001308205
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-18bdabce-02c7-48f8-8009-479001308205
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-5662e77b-391d-41fb-ac06-a27ec4002a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5662e77b-391d-41fb-ac06-a27ec4002a01
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-5662e77b-391d-41fb-ac06-a27ec4002a01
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e4405dc-1e63-444d-a3c5-d5eed7e9afd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4405dc-1e63-444d-a3c5-d5eed7e9afd7
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e4405dc-1e63-444d-a3c5-d5eed7e9afd7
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d35b011-e31d-4d58-93bd-617774672535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d35b011-e31d-4d58-93bd-617774672535
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d35b011-e31d-4d58-93bd-617774672535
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-704a7e96-ae5f-4a40-8960-9732e2f2fce9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-704a7e96-ae5f-4a40-8960-9732e2f2fce9
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-704a7e96-ae5f-4a40-8960-9732e2f2fce9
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-22ddd174-5858-45d2-9297-f7b7e15e9d68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22ddd174-5858-45d2-9297-f7b7e15e9d68
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-22ddd174-5858-45d2-9297-f7b7e15e9d68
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-24f15465-1cbb-42a0-9b6e-ba0d92acfb2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24f15465-1cbb-42a0-9b6e-ba0d92acfb2c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-24f15465-1cbb-42a0-9b6e-ba0d92acfb2c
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-86987e07-46cb-47af-b8df-cf5e8a4603f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86987e07-46cb-47af-b8df-cf5e8a4603f0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-86987e07-46cb-47af-b8df-cf5e8a4603f0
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-68530671-ce12-483c-a522-ce9159a2bd8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68530671-ce12-483c-a522-ce9159a2bd8f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-68530671-ce12-483c-a522-ce9159a2bd8f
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-80b22b3c-c16f-4a25-b9fe-b67b66be1eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b22b3c-c16f-4a25-b9fe-b67b66be1eb0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-80b22b3c-c16f-4a25-b9fe-b67b66be1eb0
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f952156-08d3-4f17-93f4-f2bd41938984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f952156-08d3-4f17-93f4-f2bd41938984
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f952156-08d3-4f17-93f4-f2bd41938984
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-9792e5b6-2850-4100-b227-6f7df593c756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9792e5b6-2850-4100-b227-6f7df593c756
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-9792e5b6-2850-4100-b227-6f7df593c756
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-d77e3ccc-a93a-453e-b069-42f3d326cfd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d77e3ccc-a93a-453e-b069-42f3d326cfd8
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d77e3ccc-a93a-453e-b069-42f3d326cfd8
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7d49e50-015f-4e7f-b7bf-45feaba8350d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7d49e50-015f-4e7f-b7bf-45feaba8350d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7d49e50-015f-4e7f-b7bf-45feaba8350d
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-da16955a-6e69-4062-91d6-7de2bea40568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da16955a-6e69-4062-91d6-7de2bea40568
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-da16955a-6e69-4062-91d6-7de2bea40568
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-15e8fed2-75bf-4260-9f37-6e88c051a51e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e8fed2-75bf-4260-9f37-6e88c051a51e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e8fed2-75bf-4260-9f37-6e88c051a51e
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-01f48482-f305-4258-92a9-c51b4a05e544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01f48482-f305-4258-92a9-c51b4a05e544
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-01f48482-f305-4258-92a9-c51b4a05e544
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-0453b1bb-da16-4d81-bad1-4d4fda505a73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0453b1bb-da16-4d81-bad1-4d4fda505a73
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0453b1bb-da16-4d81-bad1-4d4fda505a73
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8d84fc2-9736-438c-9dd8-6eff9d73dbf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8d84fc2-9736-438c-9dd8-6eff9d73dbf8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8d84fc2-9736-438c-9dd8-6eff9d73dbf8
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f08d15c-6db7-45c4-b71a-96235011ff22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f08d15c-6db7-45c4-b71a-96235011ff22
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f08d15c-6db7-45c4-b71a-96235011ff22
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-71f19e6a-88e0-492e-bb5d-565b702f7989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71f19e6a-88e0-492e-bb5d-565b702f7989
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-71f19e6a-88e0-492e-bb5d-565b702f7989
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-622d1b4f-248a-4d53-af49-dd111594fab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-622d1b4f-248a-4d53-af49-dd111594fab8
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-622d1b4f-248a-4d53-af49-dd111594fab8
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-e093f486-7d74-46ce-a546-05f428eea073

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e093f486-7d74-46ce-a546-05f428eea073
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e093f486-7d74-46ce-a546-05f428eea073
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c7a9b3e-804a-4bac-8df7-37788ae4f2ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c7a9b3e-804a-4bac-8df7-37788ae4f2ef
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c7a9b3e-804a-4bac-8df7-37788ae4f2ef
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-72f9def6-48b6-4070-83df-e2aaa78bd889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f9def6-48b6-4070-83df-e2aaa78bd889
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f9def6-48b6-4070-83df-e2aaa78bd889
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-e35e70e1-d3c2-44be-8faf-88ff17296e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e35e70e1-d3c2-44be-8faf-88ff17296e01
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e35e70e1-d3c2-44be-8faf-88ff17296e01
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-0abb8048-033e-4819-a767-d93a1be3bc22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0abb8048-033e-4819-a767-d93a1be3bc22
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0abb8048-033e-4819-a767-d93a1be3bc22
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2dd3ff6-d3ce-40f4-a00f-fd72c9e2c3fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2dd3ff6-d3ce-40f4-a00f-fd72c9e2c3fc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2dd3ff6-d3ce-40f4-a00f-fd72c9e2c3fc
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-98b4b522-0fa1-494c-96e2-677ee56db197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98b4b522-0fa1-494c-96e2-677ee56db197
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-98b4b522-0fa1-494c-96e2-677ee56db197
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-16c7e272-0129-4c0f-9419-d0de2ec9c215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16c7e272-0129-4c0f-9419-d0de2ec9c215
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-16c7e272-0129-4c0f-9419-d0de2ec9c215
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c6c95a2-8087-4185-9aee-5ead2efbe9e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6c95a2-8087-4185-9aee-5ead2efbe9e6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c6c95a2-8087-4185-9aee-5ead2efbe9e6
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf47202f-028f-4f06-a4b0-3fc334d57959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf47202f-028f-4f06-a4b0-3fc334d57959
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf47202f-028f-4f06-a4b0-3fc334d57959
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-f629a039-8e8c-4a9d-af23-e4a283698e33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f629a039-8e8c-4a9d-af23-e4a283698e33
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f629a039-8e8c-4a9d-af23-e4a283698e33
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-c639136b-de1d-4322-8caa-542af8b75065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c639136b-de1d-4322-8caa-542af8b75065
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c639136b-de1d-4322-8caa-542af8b75065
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-87713857-a18a-464f-a642-b864172f09c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87713857-a18a-464f-a642-b864172f09c2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-87713857-a18a-464f-a642-b864172f09c2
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f6ea8a6-d4dc-4517-8c05-252c2204c48d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f6ea8a6-d4dc-4517-8c05-252c2204c48d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f6ea8a6-d4dc-4517-8c05-252c2204c48d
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae28c00d-4b8d-4707-8011-2d2a16040db1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae28c00d-4b8d-4707-8011-2d2a16040db1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae28c00d-4b8d-4707-8011-2d2a16040db1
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-e73af239-b03f-4b91-bff5-dda4384c1188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e73af239-b03f-4b91-bff5-dda4384c1188
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e73af239-b03f-4b91-bff5-dda4384c1188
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-64574e6e-16db-4727-bf8f-d0dddee3d052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64574e6e-16db-4727-bf8f-d0dddee3d052
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-64574e6e-16db-4727-bf8f-d0dddee3d052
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9d13d05-d564-4739-9d2f-9ec9890edd4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d13d05-d564-4739-9d2f-9ec9890edd4a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9d13d05-d564-4739-9d2f-9ec9890edd4a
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-b385a304-a552-4b36-9c2b-03673f8d2a4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b385a304-a552-4b36-9c2b-03673f8d2a4f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b385a304-a552-4b36-9c2b-03673f8d2a4f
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a087efa-a0c9-4a93-8cd8-fd8dc5cc6e3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a087efa-a0c9-4a93-8cd8-fd8dc5cc6e3b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a087efa-a0c9-4a93-8cd8-fd8dc5cc6e3b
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc6b0d26-f0f6-4998-a5a5-2bc3d499d04c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc6b0d26-f0f6-4998-a5a5-2bc3d499d04c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc6b0d26-f0f6-4998-a5a5-2bc3d499d04c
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-32021c8e-3d1d-41a7-90a2-2a72ff7ac79d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32021c8e-3d1d-41a7-90a2-2a72ff7ac79d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-32021c8e-3d1d-41a7-90a2-2a72ff7ac79d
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-acc82566-d0d9-4b72-b2fe-6bda35ee2800

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc82566-d0d9-4b72-b2fe-6bda35ee2800
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc82566-d0d9-4b72-b2fe-6bda35ee2800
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-20c6c76a-9ad4-4c38-bfe2-03efeb5f00d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20c6c76a-9ad4-4c38-bfe2-03efeb5f00d8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-20c6c76a-9ad4-4c38-bfe2-03efeb5f00d8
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-e235f12d-79e6-443d-94b5-b1ad53fc97b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e235f12d-79e6-443d-94b5-b1ad53fc97b6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e235f12d-79e6-443d-94b5-b1ad53fc97b6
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-de2db17d-bb27-466b-809c-6c837b8d1a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de2db17d-bb27-466b-809c-6c837b8d1a30
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-de2db17d-bb27-466b-809c-6c837b8d1a30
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-54d3c780-bdbc-4d2b-aa34-f3c3eb45fa34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54d3c780-bdbc-4d2b-aa34-f3c3eb45fa34
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-54d3c780-bdbc-4d2b-aa34-f3c3eb45fa34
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5abf61a-3a6f-4d75-bef7-9876051de27e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5abf61a-3a6f-4d75-bef7-9876051de27e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5abf61a-3a6f-4d75-bef7-9876051de27e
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ff4faff-73c5-4295-8329-318adecba222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ff4faff-73c5-4295-8329-318adecba222
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ff4faff-73c5-4295-8329-318adecba222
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-71691d34-0bfa-47a2-b3ec-cb447c8e8123

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71691d34-0bfa-47a2-b3ec-cb447c8e8123
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-71691d34-0bfa-47a2-b3ec-cb447c8e8123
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-15b3182c-5a30-4efd-87fa-85678f16e70a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b3182c-5a30-4efd-87fa-85678f16e70a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-15b3182c-5a30-4efd-87fa-85678f16e70a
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9a48e5d-fd87-497c-9040-2d5ba2088837

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9a48e5d-fd87-497c-9040-2d5ba2088837
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9a48e5d-fd87-497c-9040-2d5ba2088837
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d9a48e5d-fd87-497c-9040-2d5ba2088837"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-d13049b4-95c9-4b5b-b80f-9497d0ae5e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d13049b4-95c9-4b5b-b80f-9497d0ae5e83
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d13049b4-95c9-4b5b-b80f-9497d0ae5e83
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d13049b4-95c9-4b5b-b80f-9497d0ae5e83"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-85c26bcd-f7a7-48da-9a10-325764bc6253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85c26bcd-f7a7-48da-9a10-325764bc6253
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85c26bcd-f7a7-48da-9a10-325764bc6253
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-85c26bcd-f7a7-48da-9a10-325764bc6253"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8cbb7f7-b054-4f03-b342-d6b95a0bba8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8cbb7f7-b054-4f03-b342-d6b95a0bba8b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8cbb7f7-b054-4f03-b342-d6b95a0bba8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c8cbb7f7-b054-4f03-b342-d6b95a0bba8b"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-6bf0c46e-5d7b-4520-a37f-05d8c0467457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bf0c46e-5d7b-4520-a37f-05d8c0467457
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6bf0c46e-5d7b-4520-a37f-05d8c0467457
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6bf0c46e-5d7b-4520-a37f-05d8c0467457"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d2f89be-ee43-4c10-bd05-82f4e03a5e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d2f89be-ee43-4c10-bd05-82f4e03a5e72
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d2f89be-ee43-4c10-bd05-82f4e03a5e72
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0d2f89be-ee43-4c10-bd05-82f4e03a5e72"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-a204b927-75fe-47bf-a7f4-1d2e4e24207d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a204b927-75fe-47bf-a7f4-1d2e4e24207d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a204b927-75fe-47bf-a7f4-1d2e4e24207d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a204b927-75fe-47bf-a7f4-1d2e4e24207d"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ed14017-3d07-45da-9da8-9fba1109b3b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ed14017-3d07-45da-9da8-9fba1109b3b8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ed14017-3d07-45da-9da8-9fba1109b3b8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5ed14017-3d07-45da-9da8-9fba1109b3b8"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-857397d0-56e8-4a7f-aa7a-33b4dc46f64d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-857397d0-56e8-4a7f-aa7a-33b4dc46f64d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-857397d0-56e8-4a7f-aa7a-33b4dc46f64d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-857397d0-56e8-4a7f-aa7a-33b4dc46f64d"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-25601efe-7e0d-4347-b1f5-21d1cb0cc4fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25601efe-7e0d-4347-b1f5-21d1cb0cc4fa
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25601efe-7e0d-4347-b1f5-21d1cb0cc4fa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25601efe-7e0d-4347-b1f5-21d1cb0cc4fa"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bcc43e8-7a46-497a-8c98-7756c8ddc774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bcc43e8-7a46-497a-8c98-7756c8ddc774
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bcc43e8-7a46-497a-8c98-7756c8ddc774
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2bcc43e8-7a46-497a-8c98-7756c8ddc774"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e0bd17c-9562-4b93-90e0-13c852b9645b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e0bd17c-9562-4b93-90e0-13c852b9645b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e0bd17c-9562-4b93-90e0-13c852b9645b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4e0bd17c-9562-4b93-90e0-13c852b9645b"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-2625cb06-00b8-4d71-adbf-b49dd42c0fd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2625cb06-00b8-4d71-adbf-b49dd42c0fd2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2625cb06-00b8-4d71-adbf-b49dd42c0fd2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2625cb06-00b8-4d71-adbf-b49dd42c0fd2"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-2727eb21-48e5-4f14-aa97-46393cdfd6cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2727eb21-48e5-4f14-aa97-46393cdfd6cd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2727eb21-48e5-4f14-aa97-46393cdfd6cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2727eb21-48e5-4f14-aa97-46393cdfd6cd"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-b49b353d-efd9-4dbc-80db-2695cf59ea19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b49b353d-efd9-4dbc-80db-2695cf59ea19
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b49b353d-efd9-4dbc-80db-2695cf59ea19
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b49b353d-efd9-4dbc-80db-2695cf59ea19"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-c40ac1d1-cd82-4788-91c5-7ef6b69a95b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c40ac1d1-cd82-4788-91c5-7ef6b69a95b0
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c40ac1d1-cd82-4788-91c5-7ef6b69a95b0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c40ac1d1-cd82-4788-91c5-7ef6b69a95b0"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba461e66-401b-4e8d-838b-aadb98b42189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba461e66-401b-4e8d-838b-aadb98b42189
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba461e66-401b-4e8d-838b-aadb98b42189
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba461e66-401b-4e8d-838b-aadb98b42189"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-72ae5273-5385-448d-923b-28cdfc8891a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72ae5273-5385-448d-923b-28cdfc8891a6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72ae5273-5385-448d-923b-28cdfc8891a6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-72ae5273-5385-448d-923b-28cdfc8891a6"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-80162a40-12f2-4b81-9cba-96f9a27de851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80162a40-12f2-4b81-9cba-96f9a27de851
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-80162a40-12f2-4b81-9cba-96f9a27de851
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

{"id":"acc_df2e7c67-3a01-4aad-acb0-660e0d06aa5b","handle":"qa-ba2e9bc1d0a9","displayName":"QA ba2e9bc1d0a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.107647866Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1def2bd4-ba03-4c1c-bc71-df83fb486b88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1def2bd4-ba03-4c1c-bc71-df83fb486b88
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1def2bd4-ba03-4c1c-bc71-df83fb486b88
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
correlation: qa-263ff5ae-ddf7-45b0-88dd-a9e03d81d555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-263ff5ae-ddf7-45b0-88dd-a9e03d81d555
Content-Type: application/json

--- request body ---
{"handle":"qa-ba2e9bc1d0a9","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-263ff5ae-ddf7-45b0-88dd-a9e03d81d555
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-263ff5ae-ddf7-45b0-88dd-a9e03d81d555"}
```
