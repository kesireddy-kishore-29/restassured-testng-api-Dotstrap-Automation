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
| 1 | `POST /booking` | 200 | 173 | `qa-8ad90dbe-4773-4582-a702-43afb9d8c7eb` |
| 2 | `PATCH /booking/{id}` | 200 | 177 | `qa-25fe7f8e-caee-4b34-9aa7-c7a5ffcee3d6` |
| 3 | `DELETE /booking/{id}` | 201 | 175 | `qa-1b5d0ef9-192f-49da-a401-57de38e7a778` |
| 4 | `GET /booking/{id}` | 404 | 176 | `qa-ccb0820a-cd50-4b46-a48e-fa78b8cf1f78` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-8ad90dbe-4773-4582-a702-43afb9d8c7eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ad90dbe-4773-4582-a702-43afb9d8c7eb
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-ec19f0f3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 173 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"d0-OvqvebOnFWlbrpWC0Vq9w4McPmQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4220,"booking":{"firstname":"Linus","lastname":"Guest-ec19f0f3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4220
correlation: qa-25fe7f8e-caee-4b34-9aa7-c7a5ffcee3d6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-25fe7f8e-caee-4b34-9aa7-c7a5ffcee3d6
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 177 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"b3-nfUjLwthMdCTZxeuWqZw6a6TlZI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-ec19f0f3","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4220
correlation: qa-1b5d0ef9-192f-49da-a401-57de38e7a778

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1b5d0ef9-192f-49da-a401-57de38e7a778
Content-Type: application/json

--- response: 201 in 175 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4220
correlation: qa-ccb0820a-cd50-4b46-a48e-fa78b8cf1f78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb0820a-cd50-4b46-a48e-fa78b8cf1f78
Content-Type: application/json

--- response: 404 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
