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
| 1 | `POST /booking` | 200 | 111 | `qa-cce2fa51-b111-4a98-8c1a-45c373e7b09f` |
| 2 | `PUT /booking/{id}` | 403 | 114 | `qa-ce8fc8b9-319d-4752-a77a-504a8f66cc2f` |
| 3 | `GET /booking/{id}` | 200 | 113 | `qa-dbc92726-bdc8-48d6-b349-50df5ffc9f94` |
| 4 | `DELETE /booking/{id}` | 201 | 114 | `qa-47ecbd23-942e-47c4-be22-d40cac44fc67` |
| 5 | `GET /booking/{id}` | 404 | 112 | `qa-ef51a8de-1fb3-42fe-97ea-13b10427ae07` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-cce2fa51-b111-4a98-8c1a-45c373e7b09f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cce2fa51-b111-4a98-8c1a-45c373e7b09f
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-02b85201","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 200 in 111 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"cf-doxcg6GnpuHn+FKr7E7woQMtdOw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4613,"booking":{"firstname":"Keep","lastname":"Guest-02b85201","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4613
correlation: qa-ce8fc8b9-319d-4752-a77a-504a8f66cc2f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ce8fc8b9-319d-4752-a77a-504a8f66cc2f
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-4038e917","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 403 in 114 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4613
correlation: qa-dbc92726-bdc8-48d6-b349-50df5ffc9f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbc92726-bdc8-48d6-b349-50df5ffc9f94
Content-Type: application/json

--- response: 200 in 113 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"b2-qy9eUFTsEZpR5wElCFW6m8ZGEV0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-02b85201","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4613
correlation: qa-47ecbd23-942e-47c4-be22-d40cac44fc67

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-47ecbd23-942e-47c4-be22-d40cac44fc67
Content-Type: application/json

--- response: 201 in 114 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4613
correlation: qa-ef51a8de-1fb3-42fe-97ea-13b10427ae07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef51a8de-1fb3-42fe-97ea-13b10427ae07
Content-Type: application/json

--- response: 404 in 112 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
