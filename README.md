# Northwood Staff Time Off

A simple page where Northwood Baptist Church staff request vacation, medical and other time off, see who's out, and check their balances. Pastors approve requests and keep the staff list. Leave rules follow the Employee Handbook (§07.B and §08.A).

## How it's built

- **Cloudflare Worker** (`src/index.js`) serves the page and a small API.
- **Cloudflare D1** database `northwood-staff-time-off` stores the staff list and requests.
- **Sign-in** goes through the Staff Hub (https://hub.northwoodbaptist.com). Staff sign in once there with their Northwood Tasks email and password, and this site picks it up automatically. A person's email in the Staff tab must match their Tasks email. Passwords are set in Northwood Tasks, not here. Signing out here signs out of the hub and the other Northwood sites too.
- The page itself is `public/index.html`.

## Who can do what

| | Staff | Pastors (`ADMIN_EMAILS` in `wrangler.jsonc`) |
|---|---|---|
| Request time off | Their own | Anyone's |
| See who's out | Dates only, not the reason | Everything |
| Balances | Their own | Everyone's |
| Approve / decline | — | Yes |
| Edit staff list | — | Yes |

## Deploying

Cloudflare builds and deploys automatically from the `main` branch of this repository.

To add or remove approvers, edit `ADMIN_EMAILS` in `wrangler.jsonc` and commit.

## How days are counted

Days are counted automatically from each person's work week, in whole days. Nobody can change the count, and there are no half days.

- **Class 1–3 (pastoral, full- and part-time):** Sunday–Thursday. A vacation week is 5 days. Fridays and Saturdays never count.
- **Class 4 (full-time support):** Monday–Thursday. A vacation week is 4 days. Fridays, Saturdays and Sundays never count.

## Holidays and office closures

The Holidays tab lists the days that don't count against time off:

- **Paid holidays** (Handbook §08.B) don't count for Class 1, 2 and 4. Each year's holidays are filled in automatically the first time that year is viewed: New Year's Day, the Monday after Easter, Memorial Day, Independence Day, Labor Day, Thanksgiving and the day after, Christmas Eve and Christmas Day. Pastors can remove or change any of them.
- **Office closed** days, added by pastors, don't count for anyone.
- **Floating holiday:** one per calendar year for Class 1, 2 and 4, requested with the "Floating holiday" type. It never counts against vacation.

When a pastor adds or removes a holiday or closure, any requests on those days are recounted automatically.
