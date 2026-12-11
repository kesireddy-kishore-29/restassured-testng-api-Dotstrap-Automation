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
| 1 | `POST /booking` | 200 | 178 | `qa-e3b739ba-2f65-45d1-9a13-3c25fa0e88b6` |
| 2 | `PUT /booking/{id}` | 403 | 179 | `qa-cab51ca4-efed-4a84-895c-74086df89472` |
| 3 | `GET /booking/{id}` | 200 | 183 | `qa-0cb944b4-36e8-415f-b4e3-f12abad366fa` |
| 4 | `DELETE /booking/{id}` | 201 | 181 | `qa-cd4966c0-2d06-497d-8db2-a876b9cce3a4` |
| 5 | `GET /booking/{id}` | 404 | 174 | `qa-e0afc224-692e-4222-a752-7ec805efee8b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e3b739ba-2f65-45d1-9a13-3c25fa0e88b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b739ba-2f65-45d1-9a13-3c25fa0e88b6
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-5e97ef10","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 178 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"cf-WctbenJ74Prl2dcq7i1S87PESi8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1021,"booking":{"firstname":"Keep","lastname":"Guest-5e97ef10","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1021
correlation: qa-cab51ca4-efed-4a84-895c-74086df89472

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-cab51ca4-efed-4a84-895c-74086df89472
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-e2f28d84","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 403 in 179 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1021
correlation: qa-0cb944b4-36e8-415f-b4e3-f12abad366fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb944b4-36e8-415f-b4e3-f12abad366fa
Content-Type: application/json

--- response: 200 in 183 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:54 GMT
Etag: W/"b2-S7wKzXutD6AtGOBM6E8H+922nXY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553174"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NPPjheZP5vljahpPe8NYg1isafd3%2BxvTKmdEIyf3fbo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553174"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-5e97ef10","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1021
correlation: qa-cd4966c0-2d06-497d-8db2-a876b9cce3a4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-cd4966c0-2d06-497d-8db2-a876b9cce3a4
Content-Type: application/json

--- response: 201 in 181 ms ---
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
#5 GET https://restful-booker.herokuapp.com/booking/1021
correlation: qa-e0afc224-692e-4222-a752-7ec805efee8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0afc224-692e-4222-a752-7ec805efee8b
Content-Type: application/json

--- response: 404 in 174 ms ---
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
