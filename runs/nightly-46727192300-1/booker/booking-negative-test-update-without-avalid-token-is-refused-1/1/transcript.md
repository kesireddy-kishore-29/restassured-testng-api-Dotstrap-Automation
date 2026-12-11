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
| 1 | `POST /booking` | 200 | 269 | `qa-4ce938ae-9f65-4392-8655-0659bc95b467` |
| 2 | `PUT /booking/{id}` | 403 | 260 | `qa-585d1d46-e5c5-4c7d-98ba-0e013a6b52bc` |
| 3 | `GET /booking/{id}` | 200 | 260 | `qa-5fa2026f-f731-471a-bd63-65127d903d19` |
| 4 | `DELETE /booking/{id}` | 201 | 258 | `qa-9004d424-53fe-466d-ba26-bf47ebb4d9a7` |
| 5 | `GET /booking/{id}` | 404 | 142 | `qa-d4a5c106-121b-4b61-9755-92ef9c74400f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4ce938ae-9f65-4392-8655-0659bc95b467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce938ae-9f65-4392-8655-0659bc95b467
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-a2f6d136","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 269 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"ce-Wxbt97gpDRAhpYtivejeH+ezrq4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":283,"booking":{"firstname":"Keep","lastname":"Guest-a2f6d136","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/283
correlation: qa-585d1d46-e5c5-4c7d-98ba-0e013a6b52bc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-585d1d46-e5c5-4c7d-98ba-0e013a6b52bc
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-f3dd1898","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 403 in 260 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/283
correlation: qa-5fa2026f-f731-471a-bd63-65127d903d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fa2026f-f731-471a-bd63-65127d903d19
Content-Type: application/json

--- response: 200 in 260 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"b2-qiiB7EqetXmdPbG8DONGtPK5WpY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-a2f6d136","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/283
correlation: qa-9004d424-53fe-466d-ba26-bf47ebb4d9a7

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9004d424-53fe-466d-ba26-bf47ebb4d9a7
Content-Type: application/json

--- response: 201 in 258 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/283
correlation: qa-d4a5c106-121b-4b61-9755-92ef9c74400f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4a5c106-121b-4b61-9755-92ef9c74400f
Content-Type: application/json

--- response: 404 in 142 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
