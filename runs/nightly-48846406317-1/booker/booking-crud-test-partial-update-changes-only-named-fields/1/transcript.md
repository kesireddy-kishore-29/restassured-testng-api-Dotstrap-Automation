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
| 1 | `POST /booking` | 200 | 187 | `qa-697b5e76-4206-44e5-834b-123998feb165` |
| 2 | `PATCH /booking/{id}` | 200 | 179 | `qa-ce2fa347-b380-4dc2-9535-0d8723425e9a` |
| 3 | `DELETE /booking/{id}` | 201 | 178 | `qa-765ee403-0d37-4615-85d4-97bea160badb` |
| 4 | `GET /booking/{id}` | 404 | 182 | `qa-123fc0a9-613c-4d8d-b891-60df5b02dbcf` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-697b5e76-4206-44e5-834b-123998feb165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-697b5e76-4206-44e5-834b-123998feb165
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-c7a23ce4","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 187 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"cf-A/Q+hA25qGjNASA8AuZDAB7mbSM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":716,"booking":{"firstname":"Linus","lastname":"Guest-c7a23ce4","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/716
correlation: qa-ce2fa347-b380-4dc2-9535-0d8723425e9a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ce2fa347-b380-4dc2-9535-0d8723425e9a
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 179 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:16 GMT
Etag: W/"b3-b6Rlrkc804wXBAYIaYPquIWT5YI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013336"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013336"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-c7a23ce4","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/716
correlation: qa-765ee403-0d37-4615-85d4-97bea160badb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-765ee403-0d37-4615-85d4-97bea160badb
Content-Type: application/json

--- response: 201 in 178 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:16 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013336"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013336"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/716
correlation: qa-123fc0a9-613c-4d8d-b891-60df5b02dbcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-123fc0a9-613c-4d8d-b891-60df5b02dbcf
Content-Type: application/json

--- response: 404 in 182 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:16 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013336"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013336"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
