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
| 1 | `POST /booking` | 200 | 32 | `qa-b42520e9-cb55-4ff9-af9a-47f45c1ebb8b` |
| 2 | `PATCH /booking/{id}` | 200 | 31 | `qa-d04ea297-37ae-4ca8-a694-39c0c43016fc` |
| 3 | `DELETE /booking/{id}` | 201 | 31 | `qa-9c4a55f0-dec5-4121-9b28-c5ec1f4fc0ea` |
| 4 | `GET /booking/{id}` | 404 | 36 | `qa-b83d5895-ac2f-4aaf-9cf7-c243d8f50539` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b42520e9-cb55-4ff9-af9a-47f45c1ebb8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b42520e9-cb55-4ff9-af9a-47f45c1ebb8b
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-9cc68a3a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 200 in 32 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"d0-uMz6uqYM4dYRopsryEL7bkQ8o00"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3731,"booking":{"firstname":"Linus","lastname":"Guest-9cc68a3a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/3731
correlation: qa-d04ea297-37ae-4ca8-a694-39c0c43016fc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d04ea297-37ae-4ca8-a694-39c0c43016fc
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 31 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"b3-2vSyz2oBxW+C+wbxfjuq1ScWSMM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-9cc68a3a","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3731
correlation: qa-9c4a55f0-dec5-4121-9b28-c5ec1f4fc0ea

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9c4a55f0-dec5-4121-9b28-c5ec1f4fc0ea
Content-Type: application/json

--- response: 201 in 31 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3731
correlation: qa-b83d5895-ac2f-4aaf-9cf7-c243d8f50539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b83d5895-ac2f-4aaf-9cf7-c243d8f50539
Content-Type: application/json

--- response: 404 in 36 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
