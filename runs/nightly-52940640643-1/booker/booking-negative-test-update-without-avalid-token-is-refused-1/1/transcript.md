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
| 1 | `POST /booking` | 200 | 262 | `qa-4d725c4f-f400-4e8c-ba62-d931f4cae0ce` |
| 2 | `PUT /booking/{id}` | 403 | 258 | `qa-4bce5c3e-e084-4153-87aa-1969b73604d6` |
| 3 | `GET /booking/{id}` | 200 | 219 | `qa-0acb8f13-43b5-48b2-b6d4-5d24955783da` |
| 4 | `DELETE /booking/{id}` | 201 | 255 | `qa-d7512149-80e0-4118-bc78-5edc1b16b316` |
| 5 | `GET /booking/{id}` | 404 | 256 | `qa-9584e474-01d0-4c39-a55b-bdd85f6139c7` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4d725c4f-f400-4e8c-ba62-d931f4cae0ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d725c4f-f400-4e8c-ba62-d931f4cae0ce
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-10d50b8c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 262 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"cf-ZafIVAHGfPSmIT7KLPM+jYSQxIA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2377,"booking":{"firstname":"Keep","lastname":"Guest-10d50b8c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2377
correlation: qa-4bce5c3e-e084-4153-87aa-1969b73604d6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-4bce5c3e-e084-4153-87aa-1969b73604d6
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-1f2330de","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 403 in 258 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2377
correlation: qa-0acb8f13-43b5-48b2-b6d4-5d24955783da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0acb8f13-43b5-48b2-b6d4-5d24955783da
Content-Type: application/json

--- response: 200 in 219 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"b2-pcUh9HCut6XRIuE8SmBoUHC6Qn4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-10d50b8c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2377
correlation: qa-d7512149-80e0-4118-bc78-5edc1b16b316

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d7512149-80e0-4118-bc78-5edc1b16b316
Content-Type: application/json

--- response: 201 in 255 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2377
correlation: qa-9584e474-01d0-4c39-a55b-bdd85f6139c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9584e474-01d0-4c39-a55b-bdd85f6139c7
Content-Type: application/json

--- response: 404 in 256 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
