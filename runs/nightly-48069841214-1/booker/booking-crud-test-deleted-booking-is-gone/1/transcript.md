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
| 1 | `POST /booking` | 200 | 186 | `qa-0bf21671-366b-4ae3-999e-d11ca939f244` |
| 2 | `DELETE /booking/{id}` | 201 | 177 | `qa-0c723be3-ecba-4539-aa92-200328fa2300` |
| 3 | `GET /booking/{id}` | 404 | 176 | `qa-a4b434ec-8a9e-4d48-ae3a-29653c1d0a8b` |
| 4 | `GET /booking/{id}` | 404 | 178 | `qa-0351e0bf-9a22-43f0-a783-a5a59ae76e0f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0bf21671-366b-4ae3-999e-d11ca939f244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bf21671-366b-4ae3-999e-d11ca939f244
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-bd065df6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 186 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"cd-+ndiu8i7eYXIxjF7v0aVNZeBjGQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2265,"booking":{"firstname":"QA","lastname":"Guest-bd065df6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/2265
correlation: qa-0c723be3-ecba-4539-aa92-200328fa2300

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0c723be3-ecba-4539-aa92-200328fa2300
Content-Type: application/json

--- response: 201 in 177 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2265
correlation: qa-a4b434ec-8a9e-4d48-ae3a-29653c1d0a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4b434ec-8a9e-4d48-ae3a-29653c1d0a8b
Content-Type: application/json

--- response: 404 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2265
correlation: qa-0351e0bf-9a22-43f0-a783-a5a59ae76e0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0351e0bf-9a22-43f0-a783-a5a59ae76e0f
Content-Type: application/json

--- response: 404 in 178 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
