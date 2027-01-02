# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 218 | `qa-a3ffff6c-4a07-407c-8479-664331532c25` |
| 2 | `PUT /booking/{id}` | 403 | 228 | `qa-8520438d-ad13-4a02-89fe-cda66549d71f` |
| 3 | `GET /booking/{id}` | 200 | 220 | `qa-d94b569c-c061-4077-b226-934aafdb5a50` |
| 4 | `DELETE /booking/{id}` | 201 | 226 | `qa-8ece5b01-2c63-436e-85f7-2aa64e0c9f94` |
| 5 | `GET /booking/{id}` | 404 | 292 | `qa-4a12f8d1-f40d-49a0-b9cd-47f8ef9a70c9` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a3ffff6c-4a07-407c-8479-664331532c25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3ffff6c-4a07-407c-8479-664331532c25
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-39337fa5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 218 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"cf-YAHDE8qNqE3+hrtoKOlE37IM5rU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4424,"booking":{"firstname":"Keep","lastname":"Guest-39337fa5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4424
correlation: qa-8520438d-ad13-4a02-89fe-cda66549d71f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8520438d-ad13-4a02-89fe-cda66549d71f
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-a9a4ab0e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 403 in 228 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4424
correlation: qa-d94b569c-c061-4077-b226-934aafdb5a50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d94b569c-c061-4077-b226-934aafdb5a50
Content-Type: application/json

--- response: 200 in 220 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"b2-Z2UEwVL42fPWu48dewGD7H5JdBE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-39337fa5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4424
correlation: qa-8ece5b01-2c63-436e-85f7-2aa64e0c9f94

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8ece5b01-2c63-436e-85f7-2aa64e0c9f94
Content-Type: application/json

--- response: 201 in 226 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4424
correlation: qa-4a12f8d1-f40d-49a0-b9cd-47f8ef9a70c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a12f8d1-f40d-49a0-b9cd-47f8ef9a70c9
Content-Type: application/json

--- response: 404 in 292 ms ---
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
