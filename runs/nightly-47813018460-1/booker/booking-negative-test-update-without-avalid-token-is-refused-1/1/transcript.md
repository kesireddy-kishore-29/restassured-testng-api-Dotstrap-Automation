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
| 1 | `POST /booking` | 200 | 35 | `qa-c4dbad7e-82ce-48d1-9747-135647b320de` |
| 2 | `PUT /booking/{id}` | 403 | 31 | `qa-f6d36919-0355-4945-acc5-92aa7b2e3d6b` |
| 3 | `GET /booking/{id}` | 200 | 23 | `qa-ac7cc424-1c37-447b-8f71-df580f08f077` |
| 4 | `DELETE /booking/{id}` | 201 | 22 | `qa-707e581f-29a8-45db-a40b-5ba1d72c09c3` |
| 5 | `GET /booking/{id}` | 404 | 24 | `qa-2c804cd3-d06f-4aa2-89a0-19006116c1b5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c4dbad7e-82ce-48d1-9747-135647b320de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4dbad7e-82ce-48d1-9747-135647b320de
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-299c8ffb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 35 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"cf-WVe4Vj4czdXOFxpwiYf6xSaLRok"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2331,"booking":{"firstname":"Keep","lastname":"Guest-299c8ffb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2331
correlation: qa-f6d36919-0355-4945-acc5-92aa7b2e3d6b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f6d36919-0355-4945-acc5-92aa7b2e3d6b
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-49a7e742","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 403 in 31 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2331
correlation: qa-ac7cc424-1c37-447b-8f71-df580f08f077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac7cc424-1c37-447b-8f71-df580f08f077
Content-Type: application/json

--- response: 200 in 23 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"b2-/Mag5T0Fkqso6/Y9Tb+eEjmEfmk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-299c8ffb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2331
correlation: qa-707e581f-29a8-45db-a40b-5ba1d72c09c3

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-707e581f-29a8-45db-a40b-5ba1d72c09c3
Content-Type: application/json

--- response: 201 in 22 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2331
correlation: qa-2c804cd3-d06f-4aa2-89a0-19006116c1b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c804cd3-d06f-4aa2-89a0-19006116c1b5
Content-Type: application/json

--- response: 404 in 24 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
