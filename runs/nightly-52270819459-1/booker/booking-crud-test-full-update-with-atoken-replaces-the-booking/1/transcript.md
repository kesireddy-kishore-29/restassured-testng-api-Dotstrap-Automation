# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 174 | `qa-4ea47d0f-7d28-425f-9811-a962d65a9729` |
| 2 | `PUT /booking/{id}` | 200 | 174 | `qa-df97cc5c-7132-4c11-9e18-ba68b76a8bf7` |
| 3 | `DELETE /booking/{id}` | 201 | 178 | `qa-0a680bbf-c8d8-4523-9f2c-823bd59dca6c` |
| 4 | `GET /booking/{id}` | 404 | 176 | `qa-3e9f65bb-1d67-4c9b-a0e4-e2cf28fac3fc` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4ea47d0f-7d28-425f-9811-a962d65a9729

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea47d0f-7d28-425f-9811-a962d65a9729
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-8fa117dc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"cd-Wmx0J9YXaaqIpPxkeUFC1zjTYro"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3277,"booking":{"firstname":"QA","lastname":"Guest-8fa117dc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3277
correlation: qa-df97cc5c-7132-4c11-9e18-ba68b76a8bf7

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-df97cc5c-7132-4c11-9e18-ba68b76a8bf7
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-bc903183","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:13 GMT
Etag: W/"b3-OmYRuHkpxIvWv0b9LOP7k+ety2E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451833"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451833"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-bc903183","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3277
correlation: qa-0a680bbf-c8d8-4523-9f2c-823bd59dca6c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0a680bbf-c8d8-4523-9f2c-823bd59dca6c
Content-Type: application/json

--- response: 201 in 178 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:13 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451833"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451833"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3277
correlation: qa-3e9f65bb-1d67-4c9b-a0e4-e2cf28fac3fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e9f65bb-1d67-4c9b-a0e4-e2cf28fac3fc
Content-Type: application/json

--- response: 404 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:13 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451833"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451833"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
