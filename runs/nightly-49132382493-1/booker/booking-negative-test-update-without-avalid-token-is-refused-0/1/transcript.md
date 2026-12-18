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
| 1 | `POST /booking` | 200 | 687 | `qa-0597f9dd-b409-46aa-ba73-b0a3cc006e38` |
| 2 | `PUT /booking/{id}` | 403 | 41 | `qa-edffe45f-a9ec-4550-bac3-dfdb1278f4d1` |
| 3 | `GET /booking/{id}` | 200 | 39 | `qa-4da62fde-ac82-4809-97e4-4886bb1cfb02` |
| 4 | `POST /auth` | 200 | 36 | `qa-c0162b88-c5a6-4135-8193-c851b4fbe61e` |
| 5 | `DELETE /booking/{id}` | 201 | 44 | `qa-49c80d40-f654-4b2f-b4d8-3809b8291f52` |
| 6 | `GET /booking/{id}` | 404 | 30 | `qa-00849284-c47c-4167-9eb7-a0703d67433b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0597f9dd-b409-46aa-ba73-b0a3cc006e38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0597f9dd-b409-46aa-ba73-b0a3cc006e38
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-f04f5752","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 200 in 687 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:32 GMT
Etag: W/"ce-H/QfhXIJTGA5Nheg7lxhG5HLNyY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178292"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178292"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":385,"booking":{"firstname":"Keep","lastname":"Guest-f04f5752","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/385
correlation: qa-edffe45f-a9ec-4550-bac3-dfdb1278f4d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edffe45f-a9ec-4550-bac3-dfdb1278f4d1
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-88a9145a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 403 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:32 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178292"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178292"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/385
correlation: qa-4da62fde-ac82-4809-97e4-4886bb1cfb02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4da62fde-ac82-4809-97e4-4886bb1cfb02
Content-Type: application/json

--- response: 200 in 39 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:32 GMT
Etag: W/"b2-cTMVbElKKpvSMsbeWACX3EfsC70"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178292"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178292"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-f04f5752","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c0162b88-c5a6-4135-8193-c851b4fbe61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0162b88-c5a6-4135-8193-c851b4fbe61e
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 36 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"1b-caGVmTKY5vWoRrD4os9cOJgRAm4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/385
correlation: qa-49c80d40-f654-4b2f-b4d8-3809b8291f52

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-49c80d40-f654-4b2f-b4d8-3809b8291f52
Content-Type: application/json

--- response: 201 in 44 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/385
correlation: qa-00849284-c47c-4167-9eb7-a0703d67433b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00849284-c47c-4167-9eb7-a0703d67433b
Content-Type: application/json

--- response: 404 in 30 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
