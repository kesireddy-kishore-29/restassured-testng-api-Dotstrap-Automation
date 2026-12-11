# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 113 | `qa-9f4a2c91-4c6c-4ad9-a393-b417828e48d1` |
| 2 | `PATCH /booking/{id}` | 200 | 113 | `qa-53becfc9-8023-4ec0-99da-ce85c4b5d9ac` |
| 3 | `DELETE /booking/{id}` | 201 | 115 | `qa-1fd9843f-f2c5-4247-8e98-867089c82d62` |
| 4 | `GET /booking/{id}` | 404 | 113 | `qa-55c20e61-9d7b-4c7a-9b01-ae8f0eba7a49` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-9f4a2c91-4c6c-4ad9-a393-b417828e48d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4a2c91-4c6c-4ad9-a393-b417828e48d1
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-6d51d8e7","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 200 in 113 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"d0-aaQ2AToJxecAg6fPFePBaZc3V2Q"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4622,"booking":{"firstname":"Linus","lastname":"Guest-6d51d8e7","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4622
correlation: qa-53becfc9-8023-4ec0-99da-ce85c4b5d9ac

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-53becfc9-8023-4ec0-99da-ce85c4b5d9ac
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 113 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:49 GMT
Etag: W/"b3-4tp3Nw3Vc4vs1l/qJjBiYTdy8MQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354389"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354389"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-6d51d8e7","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4622
correlation: qa-1fd9843f-f2c5-4247-8e98-867089c82d62

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1fd9843f-f2c5-4247-8e98-867089c82d62
Content-Type: application/json

--- response: 201 in 115 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:49 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354389"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354389"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4622
correlation: qa-55c20e61-9d7b-4c7a-9b01-ae8f0eba7a49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c20e61-9d7b-4c7a-9b01-ae8f0eba7a49
Content-Type: application/json

--- response: 404 in 113 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:49 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354389"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354389"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
