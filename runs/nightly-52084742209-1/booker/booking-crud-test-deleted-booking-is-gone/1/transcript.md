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
| 1 | `POST /booking` | 200 | 173 | `qa-22ca4e7b-9471-4553-ae7d-e698ece48645` |
| 2 | `DELETE /booking/{id}` | 201 | 175 | `qa-529423da-0e5d-42b1-8954-0b2176427231` |
| 3 | `GET /booking/{id}` | 404 | 176 | `qa-bc7b7826-20ff-41cf-aa2d-4ab2878fb2b6` |
| 4 | `GET /booking/{id}` | 404 | 178 | `qa-aac511db-a177-401b-9867-314952282ac3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-22ca4e7b-9471-4553-ae7d-e698ece48645

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22ca4e7b-9471-4553-ae7d-e698ece48645
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-d859d8e7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 173 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"cd-TgyKK6/VDUUAB49ICfXHWzp/zCQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4207,"booking":{"firstname":"QA","lastname":"Guest-d859d8e7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/4207
correlation: qa-529423da-0e5d-42b1-8954-0b2176427231

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-529423da-0e5d-42b1-8954-0b2176427231
Content-Type: application/json

--- response: 201 in 175 ms ---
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

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4207
correlation: qa-bc7b7826-20ff-41cf-aa2d-4ab2878fb2b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7b7826-20ff-41cf-aa2d-4ab2878fb2b6
Content-Type: application/json

--- response: 404 in 176 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4207
correlation: qa-aac511db-a177-401b-9867-314952282ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac511db-a177-401b-9867-314952282ac3
Content-Type: application/json

--- response: 404 in 178 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
