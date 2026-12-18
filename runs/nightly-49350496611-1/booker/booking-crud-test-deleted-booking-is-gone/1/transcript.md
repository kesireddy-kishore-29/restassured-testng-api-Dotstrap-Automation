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
| 1 | `POST /booking` | 200 | 195 | `qa-22a76070-b6e2-4094-9687-daa046fce442` |
| 2 | `DELETE /booking/{id}` | 201 | 191 | `qa-0290df9a-c917-478c-92dc-9ebfa5ed699c` |
| 3 | `GET /booking/{id}` | 404 | 196 | `qa-28a1a8df-73b1-4161-a59a-80bd5e11c790` |
| 4 | `GET /booking/{id}` | 404 | 195 | `qa-2eb82b4e-1f70-4529-a882-7a1b8cd83144` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-22a76070-b6e2-4094-9687-daa046fce442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a76070-b6e2-4094-9687-daa046fce442
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-70c41724","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 195 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"cd-CPaWYJ465iTOlDlxgCfGQSV9qHU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5125,"booking":{"firstname":"QA","lastname":"Guest-70c41724","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/5125
correlation: qa-0290df9a-c917-478c-92dc-9ebfa5ed699c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0290df9a-c917-478c-92dc-9ebfa5ed699c
Content-Type: application/json

--- response: 201 in 191 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/5125
correlation: qa-28a1a8df-73b1-4161-a59a-80bd5e11c790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28a1a8df-73b1-4161-a59a-80bd5e11c790
Content-Type: application/json

--- response: 404 in 196 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/5125
correlation: qa-2eb82b4e-1f70-4529-a882-7a1b8cd83144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eb82b4e-1f70-4529-a882-7a1b8cd83144
Content-Type: application/json

--- response: 404 in 195 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
