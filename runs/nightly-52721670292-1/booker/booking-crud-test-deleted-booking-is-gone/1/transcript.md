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
| 1 | `POST /booking` | 200 | 220 | `qa-9a0dd9b9-c628-40db-8790-2dbc0fe29cf2` |
| 2 | `DELETE /booking/{id}` | 201 | 265 | `qa-6fc9e2bb-0f25-462f-a69c-97bab108a356` |
| 3 | `GET /booking/{id}` | 404 | 237 | `qa-0e71c9dc-b155-41e7-8035-0dc4cd52f57a` |
| 4 | `GET /booking/{id}` | 404 | 254 | `qa-e5b06c65-d016-4b66-a6a6-d629d119739a` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-9a0dd9b9-c628-40db-8790-2dbc0fe29cf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a0dd9b9-c628-40db-8790-2dbc0fe29cf2
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-733e3feb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 220 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"cb-5w/NJK8Z7zZ14/6uIApyo6bwXeI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":62,"booking":{"firstname":"QA","lastname":"Guest-733e3feb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/62
correlation: qa-6fc9e2bb-0f25-462f-a69c-97bab108a356

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-6fc9e2bb-0f25-462f-a69c-97bab108a356
Content-Type: application/json

--- response: 201 in 265 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/62
correlation: qa-0e71c9dc-b155-41e7-8035-0dc4cd52f57a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e71c9dc-b155-41e7-8035-0dc4cd52f57a
Content-Type: application/json

--- response: 404 in 237 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/62
correlation: qa-e5b06c65-d016-4b66-a6a6-d629d119739a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b06c65-d016-4b66-a6a6-d629d119739a
Content-Type: application/json

--- response: 404 in 254 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
