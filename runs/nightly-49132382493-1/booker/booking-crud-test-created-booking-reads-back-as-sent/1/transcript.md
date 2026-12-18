# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 35 | `qa-b8cacf43-d389-46ab-82f3-aa9fbfa02110` |
| 2 | `GET /booking/{id}` | 200 | 27 | `qa-b150ef41-21ec-4d9d-8469-44c163e5081e` |
| 3 | `POST /auth` | 200 | 26 | `qa-37ad2dc0-4c19-405d-8b04-58c2530171cd` |
| 4 | `DELETE /booking/{id}` | 201 | 31 | `qa-8524bd47-f486-408b-8988-a2a09eced9e7` |
| 5 | `GET /booking/{id}` | 404 | 29 | `qa-db727a3e-48d6-49b5-82aa-e7b5cff5b0a3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b8cacf43-d389-46ab-82f3-aa9fbfa02110

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8cacf43-d389-46ab-82f3-aa9fbfa02110
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-2f0bcf91","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Late check-in"}

--- response: 200 in 35 ms ---
Content-Length: 209
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"d1-VUgEcWSLKQB6aamVKAKABLyfFD8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":396,"booking":{"firstname":"Ada","lastname":"Guest-2f0bcf91","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/396
correlation: qa-b150ef41-21ec-4d9d-8469-44c163e5081e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b150ef41-21ec-4d9d-8469-44c163e5081e
Content-Type: application/json

--- response: 200 in 27 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"b5-5Fwoik1iK8vtnM9JGxZsllIYqf8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-2f0bcf91","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-37ad2dc0-4c19-405d-8b04-58c2530171cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ad2dc0-4c19-405d-8b04-58c2530171cd
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 26 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"1b-KVsi5JAeW5h9bdyyynJJV6UVQTs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/396
correlation: qa-8524bd47-f486-408b-8988-a2a09eced9e7

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8524bd47-f486-408b-8988-a2a09eced9e7
Content-Type: application/json

--- response: 201 in 31 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/396
correlation: qa-db727a3e-48d6-49b5-82aa-e7b5cff5b0a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db727a3e-48d6-49b5-82aa-e7b5cff5b0a3
Content-Type: application/json

--- response: 404 in 29 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
