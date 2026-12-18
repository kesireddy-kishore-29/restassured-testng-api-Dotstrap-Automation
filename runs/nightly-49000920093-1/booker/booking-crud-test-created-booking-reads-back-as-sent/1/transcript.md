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
| 1 | `POST /booking` | 200 | 49 | `qa-fdc1a319-0f06-4d7f-84cc-2173e468de0b` |
| 2 | `GET /booking/{id}` | 200 | 42 | `qa-8e11d300-347e-41bc-9f79-1b6e09a039d1` |
| 3 | `POST /auth` | 200 | 39 | `qa-df913bdb-1c46-4069-86be-e4c019a951b6` |
| 4 | `DELETE /booking/{id}` | 201 | 50 | `qa-fe44932d-928f-48e6-b405-cfb250051318` |
| 5 | `GET /booking/{id}` | 404 | 42 | `qa-2cee0bcd-a03f-42f6-81d8-f4821ea03917` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-fdc1a319-0f06-4d7f-84cc-2173e468de0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdc1a319-0f06-4d7f-84cc-2173e468de0b
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-f3abf21e","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Late check-in"}

--- response: 200 in 49 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"d2-LySxRr52wJ6M45ofxJd6IZ/bYEY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4936,"booking":{"firstname":"Ada","lastname":"Guest-f3abf21e","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4936
correlation: qa-8e11d300-347e-41bc-9f79-1b6e09a039d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e11d300-347e-41bc-9f79-1b6e09a039d1
Content-Type: application/json

--- response: 200 in 42 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"b5-cPfCbtqEgoC3Ax6noYyfZ+pjPuA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-f3abf21e","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-df913bdb-1c46-4069-86be-e4c019a951b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df913bdb-1c46-4069-86be-e4c019a951b6
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 39 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"1b-ZZ8dYhjcCoIYJ0+AKZQrPZUqvFY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4936
correlation: qa-fe44932d-928f-48e6-b405-cfb250051318

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-fe44932d-928f-48e6-b405-cfb250051318
Content-Type: application/json

--- response: 201 in 50 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4936
correlation: qa-2cee0bcd-a03f-42f6-81d8-f4821ea03917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cee0bcd-a03f-42f6-81d8-f4821ea03917
Content-Type: application/json

--- response: 404 in 42 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
