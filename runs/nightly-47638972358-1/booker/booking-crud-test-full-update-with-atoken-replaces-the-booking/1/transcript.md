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
| 1 | `POST /booking` | 200 | 171 | `qa-c87750b6-5c6e-40a3-8e66-2af7f2ff8dc9` |
| 2 | `PUT /booking/{id}` | 200 | 174 | `qa-7ec4eeed-40e6-4279-b113-b94270139652` |
| 3 | `DELETE /booking/{id}` | 201 | 177 | `qa-c6b6e096-f8af-4d5e-8f4a-7c261d5d45b4` |
| 4 | `GET /booking/{id}` | 404 | 181 | `qa-5e0f7b26-2518-4ae8-9d16-a0cd0fc31127` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c87750b6-5c6e-40a3-8e66-2af7f2ff8dc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c87750b6-5c6e-40a3-8e66-2af7f2ff8dc9
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-d7ca0de0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 171 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"cd-pmCoD6gWo9MEcmCJNICHiQkY8qc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1030,"booking":{"firstname":"QA","lastname":"Guest-d7ca0de0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1030
correlation: qa-7ec4eeed-40e6-4279-b113-b94270139652

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7ec4eeed-40e6-4279-b113-b94270139652
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-02c77f35","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"b3-s899eGoZAhMSBivjQHbuJ0GcckQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-02c77f35","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-05","checkout":"2027-01-08"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1030
correlation: qa-c6b6e096-f8af-4d5e-8f4a-7c261d5d45b4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c6b6e096-f8af-4d5e-8f4a-7c261d5d45b4
Content-Type: application/json

--- response: 201 in 177 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 10:32:55 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796553175"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DXOakgeYRU%2Bog6m26jLcfnl%2F3naVogiEiKcoVyHaiQ8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796553175"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1030
correlation: qa-5e0f7b26-2518-4ae8-9d16-a0cd0fc31127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e0f7b26-2518-4ae8-9d16-a0cd0fc31127
Content-Type: application/json

--- response: 404 in 181 ms ---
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
