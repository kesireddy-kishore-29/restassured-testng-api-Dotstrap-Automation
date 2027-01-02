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
| 1 | `POST /booking` | 200 | 64 | `qa-c58617e4-df6d-40d8-b8d3-29d68e487433` |
| 2 | `DELETE /booking/{id}` | 201 | 72 | `qa-a7a3606a-7977-425c-bee1-749dc4259ff6` |
| 3 | `GET /booking/{id}` | 404 | 63 | `qa-59795b95-031a-4ea6-9b17-e4a4fd94e567` |
| 4 | `GET /booking/{id}` | 404 | 66 | `qa-5d0b96c9-77d2-4434-b20c-f47fcd77cfb4` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c58617e4-df6d-40d8-b8d3-29d68e487433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58617e4-df6d-40d8-b8d3-29d68e487433
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-24d0a1b2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 64 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"cd-KtLHkXvw9Zupyw9nKXRDgIrSdz0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3495,"booking":{"firstname":"QA","lastname":"Guest-24d0a1b2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/3495
correlation: qa-a7a3606a-7977-425c-bee1-749dc4259ff6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a7a3606a-7977-425c-bee1-749dc4259ff6
Content-Type: application/json

--- response: 201 in 72 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3495
correlation: qa-59795b95-031a-4ea6-9b17-e4a4fd94e567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59795b95-031a-4ea6-9b17-e4a4fd94e567
Content-Type: application/json

--- response: 404 in 63 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3495
correlation: qa-5d0b96c9-77d2-4434-b20c-f47fcd77cfb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d0b96c9-77d2-4434-b20c-f47fcd77cfb4
Content-Type: application/json

--- response: 404 in 66 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
