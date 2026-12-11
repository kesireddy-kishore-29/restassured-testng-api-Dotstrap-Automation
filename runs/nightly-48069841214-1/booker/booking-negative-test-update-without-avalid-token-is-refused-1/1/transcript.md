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
| 1 | `POST /booking` | 200 | 182 | `qa-4db97315-376b-449f-8736-f9e4c180e04b` |
| 2 | `PUT /booking/{id}` | 403 | 199 | `qa-08dcad9b-b5fc-43f2-ab4e-9e3eaaf3c4ac` |
| 3 | `GET /booking/{id}` | 200 | 185 | `qa-7e6df720-8395-4af5-af36-da2fdf928c7c` |
| 4 | `DELETE /booking/{id}` | 201 | 174 | `qa-0b693a09-33ae-44eb-81a5-2c2fea2d4b76` |
| 5 | `GET /booking/{id}` | 404 | 174 | `qa-a3ac5ec1-cccc-45c5-b721-627aa8ccedc2` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4db97315-376b-449f-8736-f9e4c180e04b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db97315-376b-449f-8736-f9e4c180e04b
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-075d45c4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 182 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"cf-2KRuZIyGEM0Y1v1ZK/BNyCweSF8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2261,"booking":{"firstname":"Keep","lastname":"Guest-075d45c4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2261
correlation: qa-08dcad9b-b5fc-43f2-ab4e-9e3eaaf3c4ac

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-08dcad9b-b5fc-43f2-ab4e-9e3eaaf3c4ac
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-d093adc2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 403 in 199 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2261
correlation: qa-7e6df720-8395-4af5-af36-da2fdf928c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e6df720-8395-4af5-af36-da2fdf928c7c
Content-Type: application/json

--- response: 200 in 185 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"b2-HEsGEU2n5zlpZxswG6EoTDZr/vc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-075d45c4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2261
correlation: qa-0b693a09-33ae-44eb-81a5-2c2fea2d4b76

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0b693a09-33ae-44eb-81a5-2c2fea2d4b76
Content-Type: application/json

--- response: 201 in 174 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2261
correlation: qa-a3ac5ec1-cccc-45c5-b721-627aa8ccedc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3ac5ec1-cccc-45c5-b721-627aa8ccedc2
Content-Type: application/json

--- response: 404 in 174 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
