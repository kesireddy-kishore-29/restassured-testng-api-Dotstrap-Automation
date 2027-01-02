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
| 1 | `POST /booking` | 200 | 617 | `qa-89c65178-ad69-45ee-bdcf-c36620d282b8` |
| 2 | `PUT /booking/{id}` | 403 | 197 | `qa-881543b9-9dcf-426e-92d0-c55e2dfe4871` |
| 3 | `GET /booking/{id}` | 200 | 201 | `qa-9c117823-89a5-499a-86c4-cd367a7133b1` |
| 4 | `POST /auth` | 200 | 198 | `qa-ef13eb68-d205-4dc1-b137-27b40bd6f902` |
| 5 | `DELETE /booking/{id}` | 201 | 199 | `qa-9db7f897-edcb-466e-baaa-5a1c24b06831` |
| 6 | `GET /booking/{id}` | 404 | 202 | `qa-e0a09ad6-6ccd-4080-92d2-aeb74d178fe6` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-89c65178-ad69-45ee-bdcf-c36620d282b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89c65178-ad69-45ee-bdcf-c36620d282b8
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-48401864","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 617 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:16 GMT
Etag: W/"cf-CPmskEklt0qmEp07Bmx3AY7Sf8E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qbRFinNROKwRa%2BVK07Cn1O9Av%2FiD6%2FqPaOSj8ve7ios%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537456"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qbRFinNROKwRa%2BVK07Cn1O9Av%2FiD6%2FqPaOSj8ve7ios%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537456"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1728,"booking":{"firstname":"Keep","lastname":"Guest-48401864","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1728
correlation: qa-881543b9-9dcf-426e-92d0-c55e2dfe4871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-881543b9-9dcf-426e-92d0-c55e2dfe4871
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-e6afe024","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 403 in 197 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:16 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qbRFinNROKwRa%2BVK07Cn1O9Av%2FiD6%2FqPaOSj8ve7ios%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537456"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qbRFinNROKwRa%2BVK07Cn1O9Av%2FiD6%2FqPaOSj8ve7ios%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537456"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1728
correlation: qa-9c117823-89a5-499a-86c4-cd367a7133b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c117823-89a5-499a-86c4-cd367a7133b1
Content-Type: application/json

--- response: 200 in 201 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:17 GMT
Etag: W/"b2-buirlaxVdZCIJyDl6orHbAbJ3Xc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537457"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537457"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-48401864","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-ef13eb68-d205-4dc1-b137-27b40bd6f902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef13eb68-d205-4dc1-b137-27b40bd6f902
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 198 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:17 GMT
Etag: W/"1b-fzAESXMtrO5/RTcgPlUiZl1J3FE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537457"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537457"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/1728
correlation: qa-9db7f897-edcb-466e-baaa-5a1c24b06831

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9db7f897-edcb-466e-baaa-5a1c24b06831
Content-Type: application/json

--- response: 201 in 199 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:17 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537457"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537457"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/1728
correlation: qa-e0a09ad6-6ccd-4080-92d2-aeb74d178fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0a09ad6-6ccd-4080-92d2-aeb74d178fe6
Content-Type: application/json

--- response: 404 in 202 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
