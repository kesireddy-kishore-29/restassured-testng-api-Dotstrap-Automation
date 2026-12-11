# Transcript: Wrong credentials do not receive a token

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#wrongCredentialsDoNotReceiveAToken` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /auth` | 200 | 18 | `qa-f4fc21e3-0457-44f3-b523-d6b1b917b8b1` |

## 1. POST /auth

```text
#1 POST https://restful-booker.herokuapp.com/auth
correlation: qa-f4fc21e3-0457-44f3-b523-d6b1b917b8b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4fc21e3-0457-44f3-b523-d6b1b917b8b1
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 18 ms ---
Content-Length: 28
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"1c-J3EiwfZwVQjKTKvpvazUfTni8fI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"reason":"Bad credentials"}
```
