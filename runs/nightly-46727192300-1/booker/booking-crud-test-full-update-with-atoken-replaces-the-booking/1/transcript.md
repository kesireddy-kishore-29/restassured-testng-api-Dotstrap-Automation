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
| 1 | `POST /booking` | 200 | 256 | `qa-2bed4064-4b5e-454c-a775-95d0b24ed6a5` |
| 2 | `PUT /booking/{id}` | 200 | 132 | `qa-63cdc617-45e0-426f-9ffe-9e59d4bbbe3a` |
| 3 | `DELETE /booking/{id}` | 201 | 142 | `qa-c52151b5-088a-4732-8fb5-87f106fb30c4` |
| 4 | `GET /booking/{id}` | 404 | 145 | `qa-57e82220-6d5f-4867-ab26-2232014b021f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2bed4064-4b5e-454c-a775-95d0b24ed6a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bed4064-4b5e-454c-a775-95d0b24ed6a5
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-e0ab1288","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 256 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"cc-F4XT7zZ7Vt3B5afxcbTh+VHioPo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":301,"booking":{"firstname":"QA","lastname":"Guest-e0ab1288","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/301
correlation: qa-63cdc617-45e0-426f-9ffe-9e59d4bbbe3a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-63cdc617-45e0-426f-9ffe-9e59d4bbbe3a
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-042dcd51","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 132 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"b3-cq4adNWtZ/unNPm3sxEDNHI/MCA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-042dcd51","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/301
correlation: qa-c52151b5-088a-4732-8fb5-87f106fb30c4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c52151b5-088a-4732-8fb5-87f106fb30c4
Content-Type: application/json

--- response: 201 in 142 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/301
correlation: qa-57e82220-6d5f-4867-ab26-2232014b021f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e82220-6d5f-4867-ab26-2232014b021f
Content-Type: application/json

--- response: 404 in 145 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:41 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153501"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153501"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
