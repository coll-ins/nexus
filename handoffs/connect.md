Goal: Connect fleet system live and in use by a pilot SACCO.
Done
- PR #26 merged to main (b793f07): fleet keys, conductor label, bus/stage QR, stage queue, cash accounting, Fleet desk, map bus anchored on zoom/pan. CI green; Vercel prod deployed.
- Breaker rounds per phase + final; e2e fleet simulation clean (/tmp script, not in repo).
Next
- Confirm Render backend deployed b793f07 and migrations ran (buses 0004-0005, drivers 0006-0007, companies 0025-0026, fleet 0001-0003).
- Per company: Queue setup page -> turn on queue, cash gate limit, stop fares, time bands. Off by default.
- Print bus/stage QR sheet (manager > QR codes).
- PR #27 merged (0bd950b): USSD + STK pay-by-fleet, Paybill remittances, refunds-due, Paybill review screen. All OFF until Render env set (DARAJA_*, USSD_*, CALLBACK_PROXY_HOPS=1), then `manage.py register_c2b_urls`, AT USSD callback /api/pay/ussd/<token>/.
- Test in Daraja sandbox (DEBUG on) before production.
- PR #28 merged (fa134b7): full security sweep fixes. Optional SIGNUP_OTP_REQUIRED=true on Render once AT SMS credits are confirmed.
Gotchas
- CI=1 Playwright uses `npm run preview`: rebuild before running e2e.
- fleet migration TransactionTestCases break sim tests only when labels run in odd order; full run is fine.
- Postgres+Redis test run must be serial (shared throttle cache).
