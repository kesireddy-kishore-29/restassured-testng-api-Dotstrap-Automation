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
| 1 | `POST /booking` | 200 | 227 | `qa-2cb4a598-be59-4e18-b718-3fd8851a615c` |
| 2 | `PATCH /booking/{id}` | 200 | 226 | `qa-d5fa7f71-6d19-4c70-8c73-89ecec15d8ef` |
| 3 | `DELETE /booking/{id}` | 201 | 216 | `qa-5bec6f81-3ba4-4ac9-8d3b-979cd06ad945` |
| 4 | `GET /booking/{id}` | 404 | 227 | `qa-b024fafd-7e29-40a7-bca9-279e6b9fa44b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2cb4a598-be59-4e18-b718-3fd8851a615c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cb4a598-be59-4e18-b718-3fd8851a615c
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-70e76c29","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 227 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"d0-9ZujXCc1HJvr5zei5m1UX9GUMho"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4441,"booking":{"firstname":"Linus","lastname":"Guest-70e76c29","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4441
correlation: qa-d5fa7f71-6d19-4c70-8c73-89ecec15d8ef

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d5fa7f71-6d19-4c70-8c73-89ecec15d8ef
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 226 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"b3-wFr4pgN4Qb4JY40Gu00R/Fsg7gU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-70e76c29","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4441
correlation: qa-5bec6f81-3ba4-4ac9-8d3b-979cd06ad945

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5bec6f81-3ba4-4ac9-8d3b-979cd06ad945
Content-Type: application/json

--- response: 201 in 216 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AFR4l0S3f%2B%2FBPUlgi3jQHHv6Nxfs20Dbh23HAnD90Lw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102758"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AFR4l0S3f%2B%2FBPUlgi3jQHHv6Nxfs20Dbh23HAnD90Lw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102758"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4441
correlation: qa-b024fafd-7e29-40a7-bca9-279e6b9fa44b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b024fafd-7e29-40a7-bca9-279e6b9fa44b
Content-Type: application/json

--- response: 404 in 227 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AFR4l0S3f%2B%2FBPUlgi3jQHHv6Nxfs20Dbh23HAnD90Lw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102758"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AFR4l0S3f%2B%2FBPUlgi3jQHHv6Nxfs20Dbh23HAnD90Lw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102758"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
