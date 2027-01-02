# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 938 | `qa-ed101be6-b1db-4eb5-abb2-2945ac5cd537` |
| 2 | `PUT /booking/{id}` | 403 | 247 | `qa-e0c2b208-0a1c-4cef-9f6e-17bf187ec03b` |
| 3 | `GET /booking/{id}` | 200 | 278 | `qa-bbabe2a2-b89e-4b97-90a6-13cfe3c5ca44` |
| 4 | `POST /auth` | 200 | 265 | `qa-964d1d95-37f2-4659-a57b-e35997971105` |
| 5 | `DELETE /booking/{id}` | 201 | 261 | `qa-14aa9b73-4202-4485-96ac-fb3177b7913b` |
| 6 | `GET /booking/{id}` | 404 | 236 | `qa-075ce7b7-12c1-489c-bf33-4f5709909785` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ed101be6-b1db-4eb5-abb2-2945ac5cd537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed101be6-b1db-4eb5-abb2-2945ac5cd537
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-4c0310d4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 938 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:25 GMT
Etag: W/"cf-lTniR2n8nmPDlVSsxi/Ci1WCLVc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uf9xHseo90ykgsJmwapDr1I3yFLpfJUzJfpGSlatYBU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709725"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uf9xHseo90ykgsJmwapDr1I3yFLpfJUzJfpGSlatYBU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709725"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2352,"booking":{"firstname":"Keep","lastname":"Guest-4c0310d4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2352
correlation: qa-e0c2b208-0a1c-4cef-9f6e-17bf187ec03b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0c2b208-0a1c-4cef-9f6e-17bf187ec03b
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-0e0a5cf4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 403 in 247 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:26 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=joufGTLPtZN%2BgWBwnA7eVxWWvS108ygYaXEAuoYBzC8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709726"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=joufGTLPtZN%2BgWBwnA7eVxWWvS108ygYaXEAuoYBzC8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709726"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2352
correlation: qa-bbabe2a2-b89e-4b97-90a6-13cfe3c5ca44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbabe2a2-b89e-4b97-90a6-13cfe3c5ca44
Content-Type: application/json

--- response: 200 in 278 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:26 GMT
Etag: W/"b2-wKb9TQ521wlyyxpOYSV+J0T0ncI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=joufGTLPtZN%2BgWBwnA7eVxWWvS108ygYaXEAuoYBzC8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709726"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=joufGTLPtZN%2BgWBwnA7eVxWWvS108ygYaXEAuoYBzC8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709726"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-4c0310d4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-964d1d95-37f2-4659-a57b-e35997971105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-964d1d95-37f2-4659-a57b-e35997971105
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 265 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:27 GMT
Etag: W/"1b-/JfRKyuXJZGClL6FeerCOigubUw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709727"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709727"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/2352
correlation: qa-14aa9b73-4202-4485-96ac-fb3177b7913b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-14aa9b73-4202-4485-96ac-fb3177b7913b
Content-Type: application/json

--- response: 201 in 261 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:27 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709727"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709727"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/2352
correlation: qa-075ce7b7-12c1-489c-bf33-4f5709909785

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-075ce7b7-12c1-489c-bf33-4f5709909785
Content-Type: application/json

--- response: 404 in 236 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
