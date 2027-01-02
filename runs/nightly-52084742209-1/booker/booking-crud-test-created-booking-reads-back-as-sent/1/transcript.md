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
| 1 | `POST /booking` | 200 | 182 | `qa-a4dd743f-d87a-448d-9ad4-c22d85a57126` |
| 2 | `GET /booking/{id}` | 200 | 179 | `qa-a5a7ba63-c99b-48b1-9d63-cf3d9058bcaa` |
| 3 | `POST /auth` | 200 | 179 | `qa-95f2e7e2-fbd5-401b-b00b-a38d1d0889fd` |
| 4 | `DELETE /booking/{id}` | 201 | 178 | `qa-e20eb476-b11b-458d-be66-e799698600c2` |
| 5 | `GET /booking/{id}` | 404 | 175 | `qa-33e23a6a-37a1-44d2-a6a1-b36153cd0810` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a4dd743f-d87a-448d-9ad4-c22d85a57126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4dd743f-d87a-448d-9ad4-c22d85a57126
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-99d65696","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Late check-in"}

--- response: 200 in 182 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:06 GMT
Etag: W/"d2-oC/bhDAzyBtRwBKdaCt4f1I4wAo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361946"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361946"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4197,"booking":{"firstname":"Ada","lastname":"Guest-99d65696","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4197
correlation: qa-a5a7ba63-c99b-48b1-9d63-cf3d9058bcaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5a7ba63-c99b-48b1-9d63-cf3d9058bcaa
Content-Type: application/json

--- response: 200 in 179 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:06 GMT
Etag: W/"b5-fW5WuY6Qgyk67CuBzXObIeQnvTw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361946"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361946"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-99d65696","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-95f2e7e2-fbd5-401b-b00b-a38d1d0889fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95f2e7e2-fbd5-401b-b00b-a38d1d0889fd
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 179 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"1b-9u97QFEvQhS4V1YIAddGiz/Fmis"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4197
correlation: qa-e20eb476-b11b-458d-be66-e799698600c2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e20eb476-b11b-458d-be66-e799698600c2
Content-Type: application/json

--- response: 201 in 178 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4197
correlation: qa-33e23a6a-37a1-44d2-a6a1-b36153cd0810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e23a6a-37a1-44d2-a6a1-b36153cd0810
Content-Type: application/json

--- response: 404 in 175 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
