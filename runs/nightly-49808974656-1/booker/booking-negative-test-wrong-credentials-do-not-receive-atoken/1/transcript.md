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
| 1 | `POST /auth` | 200 | 68 | `qa-d805c076-f437-43cd-ab1c-91439a8992e3` |

## 1. POST /auth

```text
#1 POST https://restful-booker.herokuapp.com/auth
correlation: qa-d805c076-f437-43cd-ab1c-91439a8992e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d805c076-f437-43cd-ab1c-91439a8992e3
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 68 ms ---
Content-Length: 28
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:42 GMT
Etag: W/"1c-J3EiwfZwVQjKTKvpvazUfTni8fI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428082"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428082"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"reason":"Bad credentials"}
```
