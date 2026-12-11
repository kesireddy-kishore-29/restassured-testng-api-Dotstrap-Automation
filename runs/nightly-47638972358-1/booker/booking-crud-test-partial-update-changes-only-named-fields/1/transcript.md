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
| 1 | `POST /booking` | 200 | 174 | `qa-a059a9c0-71bb-48b1-8f87-3f5e8ac3de3a` |
| 2 | `PATCH /booking/{id}` | 200 | 176 | `qa-0d991f74-f3d3-48ba-bdeb-87218544eb3c` |
| 3 | `DELETE /booking/{id}` | 201 | 173 | `qa-028bfff0-64fd-41bc-ac74-6f89efe6d251` |
| 4 | `GET /booking/{id}` | 404 | 177 | `qa-93a730d0-c3b7-435e-ac86-bc17506e2866` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a059a9c0-71bb-48b1-8f87-3f5e8ac3de3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a059a9c0-71bb-48b1-8f87-3f5e8ac3de3a
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-554c8a97","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"d0-axDSFFrMslCojpWu2rb4oZFfp9Q"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1034,"booking":{"firstname":"Linus","lastname":"Guest-554c8a97","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/1034
correlation: qa-0d991f74-f3d3-48ba-bdeb-87218544eb3c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0d991f74-f3d3-48ba-bdeb-87218544eb3c
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 176 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"b3-qSctatue//8Vo3Vra5yXoJRVZuA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-554c8a97","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1034
correlation: qa-028bfff0-64fd-41bc-ac74-6f89efe6d251

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-028bfff0-64fd-41bc-ac74-6f89efe6d251
Content-Type: application/json

--- response: 201 in 173 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1034
correlation: qa-93a730d0-c3b7-435e-ac86-bc17506e2866

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93a730d0-c3b7-435e-ac86-bc17506e2866
Content-Type: application/json

--- response: 404 in 177 ms ---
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
