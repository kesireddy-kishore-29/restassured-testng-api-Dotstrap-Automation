# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 619 | `qa-fe7ff429-71c4-4538-b4ad-e93ed99c80c1` |
| 2 | `PUT /booking/{id}` | 403 | 178 | `qa-fcd94ffd-3b0f-41e4-bdd2-1b2d2335bb34` |
| 3 | `GET /booking/{id}` | 200 | 184 | `qa-55e56867-5f35-4231-9bd4-8a778fbfad17` |
| 4 | `POST /auth` | 200 | 180 | `qa-38b199fb-575e-4ca5-a367-798dabe66376` |
| 5 | `DELETE /booking/{id}` | 201 | 180 | `qa-39a0fc26-c3bf-4847-9087-09ee0f09933a` |
| 6 | `GET /booking/{id}` | 404 | 178 | `qa-1ea59a92-cd3d-4d42-a49f-b077948a0138` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-fe7ff429-71c4-4538-b4ad-e93ed99c80c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe7ff429-71c4-4538-b4ad-e93ed99c80c1
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-c42a73a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 619 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:52 GMT
Etag: W/"cf-9E2BrMVP7oYQ3m0uW/p/dH021DU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wGskjycJZuqIu8ocQjOyC%2FB0xSp0iqkaKZZFybR6Fms%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553172"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wGskjycJZuqIu8ocQjOyC%2FB0xSp0iqkaKZZFybR6Fms%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553172"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1003,"booking":{"firstname":"Keep","lastname":"Guest-c42a73a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1003
correlation: qa-fcd94ffd-3b0f-41e4-bdd2-1b2d2335bb34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcd94ffd-3b0f-41e4-bdd2-1b2d2335bb34
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-b2300264","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 403 in 178 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:52 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wGskjycJZuqIu8ocQjOyC%2FB0xSp0iqkaKZZFybR6Fms%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553172"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wGskjycJZuqIu8ocQjOyC%2FB0xSp0iqkaKZZFybR6Fms%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553172"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1003
correlation: qa-55e56867-5f35-4231-9bd4-8a778fbfad17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e56867-5f35-4231-9bd4-8a778fbfad17
Content-Type: application/json

--- response: 200 in 184 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:53 GMT
Etag: W/"b2-ZCer/21rjw4pYSdPR2nx7jCLcM4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553173"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553173"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-c42a73a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-38b199fb-575e-4ca5-a367-798dabe66376

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38b199fb-575e-4ca5-a367-798dabe66376
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 180 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:53 GMT
Etag: W/"1b-5ff2DixkJDC6V4AfAnaI6nVbQiY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553173"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553173"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/1003
correlation: qa-39a0fc26-c3bf-4847-9087-09ee0f09933a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-39a0fc26-c3bf-4847-9087-09ee0f09933a
Content-Type: application/json

--- response: 201 in 180 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:53 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553173"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=vlpjrLjhbewJX7bfFiBrlqPjrx0JUguiiMRdhDTlxVk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553173"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/1003
correlation: qa-1ea59a92-cd3d-4d42-a49f-b077948a0138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea59a92-cd3d-4d42-a49f-b077948a0138
Content-Type: application/json

--- response: 404 in 178 ms ---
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
