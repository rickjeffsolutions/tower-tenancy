# TowerTenancy
> You own the land under that cell tower — now act like it

TowerTenancy rips open telecom lease contracts and shows landowners exactly how much money they've been leaving behind. It tracks every escalation clause, option window, and co-location rider in real time, then fires alerts early enough that you can actually do something about it. This is the software that turns a confused farmer into the most terrifying landlord AT&T has ever dealt with.

## Features
- Full lease document parsing with clause-level extraction for CPI triggers, option windows, and easement boundaries
- Monitors 847 county-level comp datasets to benchmark your tower rent against actual market rates
- Fires renewal alerts 18 months out so you have leverage instead of desperation
- Unauthorized equipment expansion detection — carriers bank on you not noticing
- Easement creep flagging with side-by-side visual diff against your original survey

## Supported Integrations
CoStar, LandVision, Regrid, TowerWatch API, FEMA Flood Map Service, NeuroSync Lease Intelligence, County Assessor Direct, DocuSign, Dropbox, VaultBase, CoreLogic, CellSite Analytics Pro

## Architecture
TowerTenancy runs as a set of loosely coupled microservices behind a FastAPI gateway, with each document processing pipeline isolated so a bad lease file never takes down the alert engine. Lease data and comp records are persisted in MongoDB for transactional integrity, and all active alert state is stored long-term in Redis so the system survives restarts without re-parsing your entire document vault. The comp ingestion layer runs on a nightly schedule via a custom job runner I built specifically because every off-the-shelf scheduler got in my way.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.