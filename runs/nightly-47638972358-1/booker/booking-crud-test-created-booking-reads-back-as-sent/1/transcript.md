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
| 1 | `POST /booking` | 200 | 176 | `qa-47fb41dc-8f4e-4497-8fa2-2f8c2bc56edd` |
| 2 | `GET /booking/{id}` | 200 | 178 | `qa-38e85bb0-e664-4733-8346-392d8292c660` |
| 3 | `POST /auth` | 200 | 177 | `qa-f08919c3-f4f9-4c23-8809-3649a3daba59` |
| 4 | `DELETE /booking/{id}` | 201 | 177 | `qa-d1446d57-b031-4022-a921-faf6afc0c573` |
| 5 | `GET /booking/{id}` | 404 | 176 | `qa-10106815-14fa-4c78-810a-255f3b2c739d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-47fb41dc-8f4e-4497-8fa2-2f8c2bc56edd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47fb41dc-8f4e-4497-8fa2-2f8c2bc56edd
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-779155da","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Late check-in"}

--- response: 200 in 176 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:53 GMT
Etag: W/"d2-RMY4F58WTeXYL//vwShle5IpNW8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553173"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553173"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1014,"booking":{"firstname":"Ada","lastname":"Guest-779155da","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/1014
correlation: qa-38e85bb0-e664-4733-8346-392d8292c660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38e85bb0-e664-4733-8346-392d8292c660
Content-Type: application/json

--- response: 200 in 178 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:53 GMT
Etag: W/"b5-0ESsTA7H9lCfPhv7q0f403a3cAs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553173"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553173"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-779155da","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-f08919c3-f4f9-4c23-8809-3649a3daba59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f08919c3-f4f9-4c23-8809-3649a3daba59
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 177 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"1b-Q+C+varjDBx0PBs4NYEVXssb+HM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1014
correlation: qa-d1446d57-b031-4022-a921-faf6afc0c573

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d1446d57-b031-4022-a921-faf6afc0c573
Content-Type: application/json

--- response: 201 in 177 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1014
correlation: qa-10106815-14fa-4c78-810a-255f3b2c739d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10106815-14fa-4c78-810a-255f3b2c739d
Content-Type: application/json

--- response: 404 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
