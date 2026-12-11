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
| 1 | `POST /booking` | 200 | 893 | `qa-3fae788e-40ff-4ce2-86c0-6f2353049fa4` |
| 2 | `PUT /booking/{id}` | 403 | 263 | `qa-aef7ef4e-972f-42bb-9dd2-8d5e76276026` |
| 3 | `GET /booking/{id}` | 200 | 261 | `qa-52d7e6e9-3957-4c3e-931c-7185a4f299ab` |
| 4 | `POST /auth` | 200 | 243 | `qa-3ccbc071-2779-4505-a470-0beb943905ab` |
| 5 | `DELETE /booking/{id}` | 201 | 262 | `qa-00d7a185-b05f-4139-b1a1-df8f77adabba` |
| 6 | `GET /booking/{id}` | 404 | 242 | `qa-c4227983-f332-4e42-9cc8-a37c4ba66eac` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3fae788e-40ff-4ce2-86c0-6f2353049fa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fae788e-40ff-4ce2-86c0-6f2353049fa4
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-34187d6e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 893 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:48 GMT
Etag: W/"cf-BgTWLH8u/GX7NHPTyaYjTFDwYWc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=v7QPyscjZDJ9Fpl7vBtVXOIcsuBBQehytjpN3LHDGlA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468028"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=v7QPyscjZDJ9Fpl7vBtVXOIcsuBBQehytjpN3LHDGlA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468028"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1472,"booking":{"firstname":"Keep","lastname":"Guest-34187d6e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1472
correlation: qa-aef7ef4e-972f-42bb-9dd2-8d5e76276026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef7ef4e-972f-42bb-9dd2-8d5e76276026
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-ec1be3cc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 403 in 263 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:49 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OMTatzonLrb6371lnjYET9Wexp2LgW5sDW2LCptqhlQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468029"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OMTatzonLrb6371lnjYET9Wexp2LgW5sDW2LCptqhlQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468029"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1472
correlation: qa-52d7e6e9-3957-4c3e-931c-7185a4f299ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d7e6e9-3957-4c3e-931c-7185a4f299ab
Content-Type: application/json

--- response: 200 in 261 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:49 GMT
Etag: W/"b2-/hZ7dI1Ierx9sT465VUp5joUrBM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OMTatzonLrb6371lnjYET9Wexp2LgW5sDW2LCptqhlQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468029"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OMTatzonLrb6371lnjYET9Wexp2LgW5sDW2LCptqhlQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468029"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-34187d6e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-3ccbc071-2779-4505-a470-0beb943905ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ccbc071-2779-4505-a470-0beb943905ab
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 243 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"1b-5cWL6OJAqeYKifM4tskXCzOdE2c"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/1472
correlation: qa-00d7a185-b05f-4139-b1a1-df8f77adabba

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-00d7a185-b05f-4139-b1a1-df8f77adabba
Content-Type: application/json

--- response: 201 in 262 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/1472
correlation: qa-c4227983-f332-4e42-9cc8-a37c4ba66eac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4227983-f332-4e42-9cc8-a37c4ba66eac
Content-Type: application/json

--- response: 404 in 242 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
