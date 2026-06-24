# Cattle

Central management dashboard for the Cattle Suite. Tracks branches, commits, build reports, test runs, and builder activity across the Dell server caching test infrastructure.

**What it does:**
- Manages test run records and build reports per branch and commit
- Tracks builder (CI agent) status and history
- Parses and stores test logs
- Generates situation reports (sitreps) across the cluster
- Provides the authoritative record of what ran, when, and what it produced

**Stack:** Python, Django, SQLite

---

## Cattle Suite

The Cattle Suite is a custom test automation and performance tracking platform built for Dell's proprietary server caching hardware. It managed builds, test runs, log collection, and performance reporting across physical server clusters. Dell open-sourced the full codebase when they shut down the division.

Suite components: [cattle](https://github.com/jdattilo/cattle-2.0) · [cow](https://github.com/jdattilo/cow-2.0) · [cowtracks](https://github.com/jdattilo/cowtracks-1.0) · [b2eb](https://github.com/jdattilo/b2eb-1.0) · [bicyclops](https://github.com/jdattilo/awesome-express-bicyclops) · [butterjunk](https://github.com/jdattilo/awesome-express-butterjunk)
