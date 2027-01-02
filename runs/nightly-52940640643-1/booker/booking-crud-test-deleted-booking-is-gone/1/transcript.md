# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 255 | `qa-d296d9d2-6e60-4ce5-b842-cd31e11a806d` |
| 2 | `DELETE /booking/{id}` | 201 | 255 | `qa-59d31f86-f5e9-40ba-945c-d40b0211eaa2` |
| 3 | `GET /booking/{id}` | 404 | 258 | `qa-e32edc77-686c-4f6a-8d61-8e166720e4de` |
| 4 | `GET /booking/{id}` | 404 | 257 | `qa-346a0d47-7053-4e5c-8356-05a265d75ee4` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-d296d9d2-6e60-4ce5-b842-cd31e11a806d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d296d9d2-6e60-4ce5-b842-cd31e11a806d
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-45c2a0e2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 255 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"cd-f50pCI7sdRpKE85iEFmK1GeA9is"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2388,"booking":{"firstname":"QA","lastname":"Guest-45c2a0e2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/2388
correlation: qa-59d31f86-f5e9-40ba-945c-d40b0211eaa2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-59d31f86-f5e9-40ba-945c-d40b0211eaa2
Content-Type: application/json

--- response: 201 in 255 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2388
correlation: qa-e32edc77-686c-4f6a-8d61-8e166720e4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e32edc77-686c-4f6a-8d61-8e166720e4de
Content-Type: application/json

--- response: 404 in 258 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2388
correlation: qa-346a0d47-7053-4e5c-8356-05a265d75ee4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-346a0d47-7053-4e5c-8356-05a265d75ee4
Content-Type: application/json

--- response: 404 in 257 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
