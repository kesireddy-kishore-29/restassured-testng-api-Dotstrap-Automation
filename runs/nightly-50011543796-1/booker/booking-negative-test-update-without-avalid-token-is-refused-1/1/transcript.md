# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 122 | `qa-98315b1e-4365-4a39-beeb-41d69da5091e` |
| 2 | `PUT /booking/{id}` | 403 | 100 | `qa-307498c5-b1cf-4777-af54-4cc46f292d82` |
| 3 | `GET /booking/{id}` | 200 | 106 | `qa-0ca6ad1b-3dae-45df-a1d3-8c8758b9d27a` |
| 4 | `DELETE /booking/{id}` | 201 | 109 | `qa-631f40cb-2037-47cb-b123-364965337beb` |
| 5 | `GET /booking/{id}` | 404 | 115 | `qa-8fdad46d-4c9b-4f1d-9622-2d89464ba61b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-98315b1e-4365-4a39-beeb-41d69da5091e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98315b1e-4365-4a39-beeb-41d69da5091e
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-dbcca8f6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 200 in 122 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"cf-TPlp1uf95TM0mO9Jj1weipvGH/k"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2501,"booking":{"firstname":"Keep","lastname":"Guest-dbcca8f6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2501
correlation: qa-307498c5-b1cf-4777-af54-4cc46f292d82

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-307498c5-b1cf-4777-af54-4cc46f292d82
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-67711a28","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 403 in 100 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2501
correlation: qa-0ca6ad1b-3dae-45df-a1d3-8c8758b9d27a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ca6ad1b-3dae-45df-a1d3-8c8758b9d27a
Content-Type: application/json

--- response: 200 in 106 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"b2-upu6nUg/0CwAPdZGAa8xe17DNes"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-dbcca8f6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2501
correlation: qa-631f40cb-2037-47cb-b123-364965337beb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-631f40cb-2037-47cb-b123-364965337beb
Content-Type: application/json

--- response: 201 in 109 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2501
correlation: qa-8fdad46d-4c9b-4f1d-9622-2d89464ba61b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fdad46d-4c9b-4f1d-9622-2d89464ba61b
Content-Type: application/json

--- response: 404 in 115 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
