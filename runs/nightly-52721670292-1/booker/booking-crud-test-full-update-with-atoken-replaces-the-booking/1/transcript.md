# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 261 | `qa-d8e2b3c3-866f-4acd-a440-8c948eedf4ba` |
| 2 | `PUT /booking/{id}` | 200 | 266 | `qa-dd6dd173-ffb8-4ae1-8745-b913796ba780` |
| 3 | `DELETE /booking/{id}` | 201 | 260 | `qa-95e28efb-ccc7-45d6-96e7-12cc96176abb` |
| 4 | `GET /booking/{id}` | 404 | 268 | `qa-cbee6e24-7692-4ced-8f64-f7881453467f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-d8e2b3c3-866f-4acd-a440-8c948eedf4ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8e2b3c3-866f-4acd-a440-8c948eedf4ba
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-3e78d7a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 261 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"cb-yy9eFuq245cEFnxNFa2MXCypwCs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":68,"booking":{"firstname":"QA","lastname":"Guest-3e78d7a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/68
correlation: qa-dd6dd173-ffb8-4ae1-8745-b913796ba780

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-dd6dd173-ffb8-4ae1-8745-b913796ba780
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-5945aa68","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 266 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"b3-2ttd69rV182d6qkbWFjq/ZxseMs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-5945aa68","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/68
correlation: qa-95e28efb-ccc7-45d6-96e7-12cc96176abb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-95e28efb-ccc7-45d6-96e7-12cc96176abb
Content-Type: application/json

--- response: 201 in 260 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:14 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623074"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623074"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/68
correlation: qa-cbee6e24-7692-4ced-8f64-f7881453467f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbee6e24-7692-4ced-8f64-f7881453467f
Content-Type: application/json

--- response: 404 in 268 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:14 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623074"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623074"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
