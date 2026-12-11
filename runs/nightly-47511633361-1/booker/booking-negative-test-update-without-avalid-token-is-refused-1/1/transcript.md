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
| 1 | `POST /booking` | 200 | 242 | `qa-aef25865-4779-4864-b167-c187553733eb` |
| 2 | `PUT /booking/{id}` | 403 | 258 | `qa-65c77bec-8572-4757-be41-4db250cf5053` |
| 3 | `GET /booking/{id}` | 200 | 261 | `qa-4d41051a-c4bb-4836-be1d-5ef8103ac1ac` |
| 4 | `DELETE /booking/{id}` | 201 | 261 | `qa-51300773-9ade-4531-a2fd-b9549e730da0` |
| 5 | `GET /booking/{id}` | 404 | 259 | `qa-98b7594d-7f1c-45e5-bf93-1004bb847e01` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-aef25865-4779-4864-b167-c187553733eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef25865-4779-4864-b167-c187553733eb
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-44a16b7a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 242 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"cf-pp7dF8NSl9ofN2fIg3T+kXsgoMs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1497,"booking":{"firstname":"Keep","lastname":"Guest-44a16b7a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1497
correlation: qa-65c77bec-8572-4757-be41-4db250cf5053

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-65c77bec-8572-4757-be41-4db250cf5053
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-2338c2ee","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 403 in 258 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1497
correlation: qa-4d41051a-c4bb-4836-be1d-5ef8103ac1ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d41051a-c4bb-4836-be1d-5ef8103ac1ac
Content-Type: application/json

--- response: 200 in 261 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"b2-iuxTp1cYpb06qbkLiJkXKhObPSM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-44a16b7a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1497
correlation: qa-51300773-9ade-4531-a2fd-b9549e730da0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-51300773-9ade-4531-a2fd-b9549e730da0
Content-Type: application/json

--- response: 201 in 261 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1497
correlation: qa-98b7594d-7f1c-45e5-bf93-1004bb847e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98b7594d-7f1c-45e5-bf93-1004bb847e01
Content-Type: application/json

--- response: 404 in 259 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
