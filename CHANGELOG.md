# CHANGELOG

All notable changes to TowerTenancy are documented here.

---

## [2.4.1] - 2026-04-11

- Hotfix for CPI escalation parser choking on leases that use the "urban wage earner" index variant instead of the standard all-cities index — was silently miscalculating trigger dates for about 12% of uploads (#1421)
- Fixed a regression in the renewal deadline countdown logic that was off by one month when the anchor date fell on the 31st
- Minor UI fixes

---

## [2.4.0] - 2026-02-28

- Co-location rider detection is substantially better now — rewrote the clause fingerprinting logic to catch the sneaky indemnification language carriers started using in 2019 that we were missing (#1337)
- Added county-level comp data for 14 more markets in the Southeast, mostly rural Georgia and Alabama where we had basically no coverage before (#1291)
- Easement boundary alerts now flag equipment footprint expansions as small as 4 square feet, down from the previous 15 sq ft threshold that was honestly too coarse to be useful
- Performance improvements

---

## [2.3.0] - 2025-10-14

- Overhauled the 18-month renewal window alert system — users can now configure a secondary 24-month "soft warning" for landowners who want more runway before engaging a tower consultant (#892)
- PDF parser now handles scanned documents significantly better; the old OCR pipeline was mangling clause numbers on anything older than about 2003 which made cross-referencing a mess (#901)
- Carrier equipment inventory tracking added to the dashboard — lets you see exactly what's physically on your tower versus what the lease actually authorizes

---

## [2.1.3] - 2025-07-03

- Emergency patch for the market comp API integration going stale — the data vendor quietly changed their rate card format in June and we were serving 8-month-old rent comps without realizing it (#441)
- Hardened the option window parser against leases where the escalation schedule is buried in an exhibit rather than the main body of the contract, which is apparently very common in Texas