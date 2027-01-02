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
| 1 | `POST /booking` | 200 | 217 | `qa-05943aed-b05f-4a0c-b2e8-a3507f34e511` |
| 2 | `DELETE /booking/{id}` | 201 | 231 | `qa-a73fd7f0-d481-4baf-a9c6-34aba80433b3` |
| 3 | `GET /booking/{id}` | 404 | 226 | `qa-20f130f6-adc0-4259-8aaa-8775a815e783` |
| 4 | `GET /booking/{id}` | 404 | 224 | `qa-3609bb17-bd5a-4b27-8cc2-cd0b5b6679ed` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-05943aed-b05f-4a0c-b2e8-a3507f34e511

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05943aed-b05f-4a0c-b2e8-a3507f34e511
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-2e82ebcc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 217 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"cd-IGiNbDKGrfwoJZvc53Y6cg41gNE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4430,"booking":{"firstname":"QA","lastname":"Guest-2e82ebcc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/4430
correlation: qa-a73fd7f0-d481-4baf-a9c6-34aba80433b3

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a73fd7f0-d481-4baf-a9c6-34aba80433b3
Content-Type: application/json

--- response: 201 in 231 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4430
correlation: qa-20f130f6-adc0-4259-8aaa-8775a815e783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20f130f6-adc0-4259-8aaa-8775a815e783
Content-Type: application/json

--- response: 404 in 226 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4430
correlation: qa-3609bb17-bd5a-4b27-8cc2-cd0b5b6679ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3609bb17-bd5a-4b27-8cc2-cd0b5b6679ed
Content-Type: application/json

--- response: 404 in 224 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
