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
| 1 | `POST /booking` | 200 | 186 | `qa-20f73978-4202-4c9a-8b40-0ffa6009ecce` |
| 2 | `DELETE /booking/{id}` | 201 | 182 | `qa-2eec43a0-839d-4b25-a77a-29474982d092` |
| 3 | `GET /booking/{id}` | 404 | 184 | `qa-5b0c86de-d2ee-4ede-bbe2-30fdaae53b83` |
| 4 | `GET /booking/{id}` | 404 | 180 | `qa-89137384-9d68-4cd7-a658-e086ee026cb3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-20f73978-4202-4c9a-8b40-0ffa6009ecce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20f73978-4202-4c9a-8b40-0ffa6009ecce
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-3b424861","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 186 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"cc-14D1qoDP8Tt4Lda/lDN38EANpLI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":707,"booking":{"firstname":"QA","lastname":"Guest-3b424861","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/707
correlation: qa-2eec43a0-839d-4b25-a77a-29474982d092

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2eec43a0-839d-4b25-a77a-29474982d092
Content-Type: application/json

--- response: 201 in 182 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/707
correlation: qa-5b0c86de-d2ee-4ede-bbe2-30fdaae53b83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b0c86de-d2ee-4ede-bbe2-30fdaae53b83
Content-Type: application/json

--- response: 404 in 184 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/707
correlation: qa-89137384-9d68-4cd7-a658-e086ee026cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89137384-9d68-4cd7-a658-e086ee026cb3
Content-Type: application/json

--- response: 404 in 180 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
