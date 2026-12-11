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
| 1 | `POST /booking` | 200 | 175 | `qa-33783d03-c0dc-4c71-af1c-f00c06110737` |
| 2 | `DELETE /booking/{id}` | 201 | 175 | `qa-89ac59e9-1058-4852-af97-ce3515288a45` |
| 3 | `GET /booking/{id}` | 404 | 172 | `qa-9f9d9d07-4523-47c8-971b-db16e706263a` |
| 4 | `GET /booking/{id}` | 404 | 173 | `qa-2ea501c2-64f6-4378-bc68-3f8841aa8b73` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-33783d03-c0dc-4c71-af1c-f00c06110737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33783d03-c0dc-4c71-af1c-f00c06110737
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-d6a2de66","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 175 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"cd-IYdH9XRUPHX//7ZrHaCGF/m60OM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1025,"booking":{"firstname":"QA","lastname":"Guest-d6a2de66","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/1025
correlation: qa-89ac59e9-1058-4852-af97-ce3515288a45

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-89ac59e9-1058-4852-af97-ce3515288a45
Content-Type: application/json

--- response: 201 in 175 ms ---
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

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1025
correlation: qa-9f9d9d07-4523-47c8-971b-db16e706263a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f9d9d07-4523-47c8-971b-db16e706263a
Content-Type: application/json

--- response: 404 in 172 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1025
correlation: qa-2ea501c2-64f6-4378-bc68-3f8841aa8b73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea501c2-64f6-4378-bc68-3f8841aa8b73
Content-Type: application/json

--- response: 404 in 173 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
