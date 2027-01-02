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
| 1 | `POST /booking` | 200 | 174 | `qa-4ebb3e2c-92af-481b-8547-ff477403e9ef` |
| 2 | `DELETE /booking/{id}` | 201 | 174 | `qa-70c3eed6-1498-44c1-9421-d5c7f5f25c26` |
| 3 | `GET /booking/{id}` | 404 | 173 | `qa-10a085bd-cfe7-4f65-bd25-e2d52a0c28a0` |
| 4 | `GET /booking/{id}` | 404 | 171 | `qa-a98aa076-043b-47a1-a16c-5990852398c3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4ebb3e2c-92af-481b-8547-ff477403e9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ebb3e2c-92af-481b-8547-ff477403e9ef
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-630db8ef","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"cd-D7gjriO4/j+bXQ4ZP9ArcZ+sq6E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3274,"booking":{"firstname":"QA","lastname":"Guest-630db8ef","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/3274
correlation: qa-70c3eed6-1498-44c1-9421-d5c7f5f25c26

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-70c3eed6-1498-44c1-9421-d5c7f5f25c26
Content-Type: application/json

--- response: 201 in 174 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3274
correlation: qa-10a085bd-cfe7-4f65-bd25-e2d52a0c28a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a085bd-cfe7-4f65-bd25-e2d52a0c28a0
Content-Type: application/json

--- response: 404 in 173 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3274
correlation: qa-a98aa076-043b-47a1-a16c-5990852398c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a98aa076-043b-47a1-a16c-5990852398c3
Content-Type: application/json

--- response: 404 in 171 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
