# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 174 | `qa-233db64b-8d6b-44e2-a91c-7d1543bde169` |
| 2 | `PATCH /booking/{id}` | 200 | 177 | `qa-7361f30e-7c54-4daf-8dad-a6541141439d` |
| 3 | `DELETE /booking/{id}` | 201 | 173 | `qa-cd1f74f6-3e2c-408e-b365-8e39e81c0ea4` |
| 4 | `GET /booking/{id}` | 404 | 173 | `qa-5faf603b-7131-4e3c-91d4-389dd6815c78` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-233db64b-8d6b-44e2-a91c-7d1543bde169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-233db64b-8d6b-44e2-a91c-7d1543bde169
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-a5130369","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:13 GMT
Etag: W/"d0-wSSShOn9A8yjNW2k4anN1rdYiz4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451833"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451833"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3279,"booking":{"firstname":"Linus","lastname":"Guest-a5130369","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/3279
correlation: qa-7361f30e-7c54-4daf-8dad-a6541141439d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7361f30e-7c54-4daf-8dad-a6541141439d
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 177 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:13 GMT
Etag: W/"b3-ZB6ROLK5hv9b2FtTG1d+DUXhNjc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451833"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sG7vFxT2UFdLz0yqwgRPcX8WSYXiopEPGIA7Oli3hQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451833"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-a5130369","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3279
correlation: qa-cd1f74f6-3e2c-408e-b365-8e39e81c0ea4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-cd1f74f6-3e2c-408e-b365-8e39e81c0ea4
Content-Type: application/json

--- response: 201 in 173 ms ---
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
#4 GET https://restful-booker.herokuapp.com/booking/3279
correlation: qa-5faf603b-7131-4e3c-91d4-389dd6815c78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5faf603b-7131-4e3c-91d4-389dd6815c78
Content-Type: application/json

--- response: 404 in 173 ms ---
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
