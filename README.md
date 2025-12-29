# OutSystems Mini Lab: CRUD + REST

A small personal demo built to practice two fundamentals in OutSystems:
1) CRUD for a simple entity
2) Consuming a public REST API and persisting a value

This repo also includes short developer-style docs (getting started + troubleshooting).

> Note: This is a personal learning project. It contains no proprietary code, data, or internal documentation.
> All entities and examples are fictional.

## What’s inside
- `outsystems/OutSystemsMiniLab.oap` — exported OutSystems application (you will add this after exporting)
- `docs/getting-started.md` — how to import, run, and test
- `docs/pitfalls-and-debugging.md` — common issues and quick fixes
- `assets/screenshots/` — optional screenshots

## App overview
The app manages “Incidents” with these fields:
- Title, Description, Severity, Status, CreatedOn
- SuggestedResolution (filled via REST call)

REST API used (no auth):
- `GET https://api.adviceslip.com/advice`

Docs:
- Getting started → `docs/getting-started.md`
- Pitfalls & debugging → `docs/pitfalls-and-debugging.md`
