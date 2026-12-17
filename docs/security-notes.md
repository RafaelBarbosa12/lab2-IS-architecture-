# Security notes

Classroom accounts only, as given in the lab: `student` / `student123` (`USER`) and `admin` / `admin123` (`ADMIN`). Passwords are encoded with BCrypt in memory. They are not stored in MySQL.

## Route rules

Rules are declared from the most specific to the most general:

1. `GET /actuator/health` and `GET /actuator/prometheus` are public so Prometheus can scrape metrics.
2. `/api/public/**` is public.
3. `/api/admin/**` requires `ADMIN`.
4. `/api/**` requires `USER` or `ADMIN`.
5. Any other request must be authenticated.

`/api/admin/**` has to be declared before `/api/**`. Spring Security uses the first matching rule. `/api/**` also matches `/api/admin/**`. If the broader rule came first, an authenticated `USER` would be allowed onto the admin route and the `ADMIN` rule would never be evaluated.

## 401 and 403

`401 Unauthorized` means the request is not authenticated. An anonymous call to `/api/hello` or `/api/admin/report` gets 401.

`403 Forbidden` means the user is authenticated but is not allowed to perform the action. `student` (`USER`) can call `/api/hello` and receives 403 on `/api/admin/report`.

## Password encoding

BCrypt is a one-way adaptive hash. The application stores the hash, not the password. A leaked user store does not reveal the password, and the work factor slows guessing.

## In-memory users

The two accounts exist only inside the running process. They disappear when the application stops, they cannot be changed without a code change, and they are not shared across instances. That is enough for this exercise. It is not suitable for production.

Loading users and roles from MySQL would require a user and role model, a `UserDetailsService` that reads them, and the same `PasswordEncoder`. The route rules in `SecurityFilterChain` would stay as they are. That persistence is not part of this lab.

## Check on this machine

The API listens on port 8081. Status codes:

| Request | Anonymous | USER (`student`) | ADMIN (`admin`) |
| --- | --- | --- | --- |
| GET /api/public/ping | 200 | 200 | 200 |
| GET /api/hello | 401 | 200 | 200 |
| GET /api/admin/report | 401 | 403 | 200 |

## CSRF

The default CSRF protection is left unchanged, as the lab asks for browser applications. The three demo endpoints are `GET` routes and were checked with HTTP Basic authentication.
