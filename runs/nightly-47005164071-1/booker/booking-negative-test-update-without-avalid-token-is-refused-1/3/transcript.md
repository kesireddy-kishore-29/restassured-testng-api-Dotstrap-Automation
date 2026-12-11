# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 3 |
| Status | failed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 200 | `qa-70a51c61-d2fe-44ee-b152-76e8b224b07a` |
| 2 | `PUT /booking/{id}` | 403 | 200 | `qa-b0654737-29fa-41b2-9eeb-e2a4b0d5af31` |
| 3 | `GET /booking/{id}` | 200 | 197 | `qa-25ba05ca-9a12-4b43-99d6-c1c08deeedf4` |
| 4 | `DELETE /booking/{id}` | 403 | 201 | `qa-23ecee3f-716d-48be-8561-001078d55e2b` |
| 5 | `DELETE /booking/{id}` | 403 | 192 | `qa-8c5b83e4-7801-402a-8e68-5dc8aa0f9a31` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-70a51c61-d2fe-44ee-b152-76e8b224b07a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a51c61-d2fe-44ee-b152-76e8b224b07a
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-65c68279","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 200 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"cd-IkXpw9exMPahveulOCrrA3Lpk08"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":38,"booking":{"firstname":"Keep","lastname":"Guest-65c68279","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/38
correlation: qa-b0654737-29fa-41b2-9eeb-e2a4b0d5af31

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b0654737-29fa-41b2-9eeb-e2a4b0d5af31
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-b6ef0207","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 200 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/38
correlation: qa-25ba05ca-9a12-4b43-99d6-c1c08deeedf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25ba05ca-9a12-4b43-99d6-c1c08deeedf4
Content-Type: application/json

--- response: 200 in 197 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"b2-lV32y6+wp+xrzrsfHogKc7CRmxg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-65c68279","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/38
correlation: qa-23ecee3f-716d-48be-8561-001078d55e2b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-23ecee3f-716d-48be-8561-001078d55e2b
Content-Type: application/json

--- response: 403 in 201 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/38
correlation: qa-8c5b83e4-7801-402a-8e68-5dc8aa0f9a31

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8c5b83e4-7801-402a-8e68-5dc8aa0f9a31
Content-Type: application/json

--- response: 403 in 192 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
