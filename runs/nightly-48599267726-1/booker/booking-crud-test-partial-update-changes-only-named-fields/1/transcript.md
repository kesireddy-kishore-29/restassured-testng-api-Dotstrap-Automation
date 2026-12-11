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
| 1 | `POST /booking` | 200 | 18 | `qa-248fb48f-4c19-489a-b81b-1f5cf2f4dc8f` |
| 2 | `PATCH /booking/{id}` | 200 | 22 | `qa-08bacbff-ee19-46d9-a7b5-bd06ebd8c66e` |
| 3 | `DELETE /booking/{id}` | 201 | 21 | `qa-1f4f83ac-5e60-4f07-a801-3bd56abef024` |
| 4 | `GET /booking/{id}` | 404 | 16 | `qa-63680b13-74e0-42d0-aebf-77bf484afc4d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-248fb48f-4c19-489a-b81b-1f5cf2f4dc8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-248fb48f-4c19-489a-b81b-1f5cf2f4dc8f
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-1505aec3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 200 in 18 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"d0-fzIBYHNcffdlds5dNJDjc1sRItI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3838,"booking":{"firstname":"Linus","lastname":"Guest-1505aec3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/3838
correlation: qa-08bacbff-ee19-46d9-a7b5-bd06ebd8c66e

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-08bacbff-ee19-46d9-a7b5-bd06ebd8c66e
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 22 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"b3-7J8ZJPG+IW9cvgYwBHboceyoHHk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-1505aec3","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3838
correlation: qa-1f4f83ac-5e60-4f07-a801-3bd56abef024

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1f4f83ac-5e60-4f07-a801-3bd56abef024
Content-Type: application/json

--- response: 201 in 21 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3838
correlation: qa-63680b13-74e0-42d0-aebf-77bf484afc4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63680b13-74e0-42d0-aebf-77bf484afc4d
Content-Type: application/json

--- response: 404 in 16 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
