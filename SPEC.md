# Campground Bot — Project Spec

## Status

**Implementation**: Live in claude-butler at `/home/mini-dev/claude-butler`
- Monitor module: `src/campground-monitor.js`
- Butler skill: `skills/campground/`
- Watch config: `state/campground-watches.json`
- Setup: `bash scripts/campground-setup.sh`
- Restart butler to activate: `systemctl --user restart claude-butler`

**Goal**: An automated system that researches, monitors, and books California campgrounds based on your preferences — so you don't have to fight the 6am refresh battle.

---

## Problem

California campground reservations are brutally competitive:
- Yosemite, Big Sur, Joshua Tree — all release slots 6 months out, snapped up in minutes
- ReserveCalifornia and Recreation.gov are slow, have bad search UX, and no alerting
- No way to express "I want a site near water, with shade, in the Sierras, any weekend in July"

---

## Target Platforms

| Platform | Sites Covered | API Available | Auto-Book Feasibility |
|----------|--------------|---------------|-----------------------|
| Recreation.gov | Federal (NPS, USFS) | Yes (public) | Medium — has an API |
| ReserveCalifornia | CA State Parks | No public API | Hard — scraping only |
| Hipcamp | Private land + overflow | No public API | Hard — login-gated |
| Dyrt | Aggregator | Limited API | Low priority |

**MVP Target**: Recreation.gov (best API) + ReserveCalifornia (biggest CA inventory)

---

## Core Features

### 1. Search & Research
- Input: area name, radius, date range, group size, site preferences
- Output: ranked list of matching campgrounds with availability
- Preferences: hookups, shade, water proximity, pet-friendly, walk-in vs drive-in

### 2. Monitor & Watch
- Set a "watch" on a campground + date range
- Poll on a configurable schedule (e.g. every 15 min for hot sites, hourly for others)
- Detect cancellations / newly released slots

### 3. Notify
- Alert via Telegram (natural fit given your setup)
- Include: campsite name, dates available, direct booking link, map preview
- Priority alerts for high-match scores

### 4. Auto-Book (Phase 2)
- Store payment info securely (or prompt at booking time via Telegram)
- On availability match: attempt booking via browser automation (Playwright)
- Confirm via Telegram before charge, or "auto-approve" for pre-configured watches
- ToS note: automation violates most platforms' ToS — proceed with awareness

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Scheduler                         │
│         (cron / BullMQ / node-cron)                 │
└──────────────┬──────────────┬────────────────────────┘
               │              │
       ┌───────▼──┐    ┌──────▼──────┐
       │ Scraper  │    │ API Client  │
       │ (Playwright)  │ (Recreation │
       │ ReserveCA│    │  .gov API)  │
       └───────┬──┘    └──────┬──────┘
               │              │
       ┌───────▼──────────────▼──────┐
       │        Availability DB       │
       │   (SQLite or Postgres)      │
       └───────────────┬─────────────┘
                       │
       ┌───────────────▼─────────────┐
       │        Matcher Engine        │
       │   (score sites vs watches)  │
       └───────────────┬─────────────┘
                       │
          ┌────────────▼────────────┐
          │      Notifier           │
          │   (Telegram Bot API)    │
          └────────────┬────────────┘
                       │
          ┌────────────▼────────────┐
          │    Booker (Phase 2)     │
          │  (Playwright + confirm) │
          └─────────────────────────┘
```

---

## Tech Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Runtime | Node.js (TypeScript) | Strong ecosystem for scraping + bots |
| Scheduler | BullMQ + Redis | Reliable job queues, retry logic |
| Scraping | Playwright | Headless Chrome, handles JS-heavy sites |
| DB | SQLite (MVP) → Postgres | Low ops burden for MVP |
| Notifications | Grammy (Telegram Bot) | Already used in claude-butler |
| Deployment | Fly.io or Railway | Persistent process + Redis included |
| Config | YAML watch files | Human-editable, version-controllable |

---

## Watch Configuration (YAML)

```yaml
# watches/sierra-july.yaml
name: "Sierra July Weekend"
dates:
  start: "2026-07-01"
  end: "2026-07-31"
  min_nights: 2
  days: [friday, saturday]  # arrival days

areas:
  - name: "Eastern Sierra"
    lat: 37.6
    lng: -118.9
    radius_miles: 50

preferences:
  group_size: 4
  hookups: false
  shade: preferred
  water_proximity: preferred
  pet_friendly: true
  site_types: [standard, walk-in]

platforms: [recreation_gov, reserve_california]

alert:
  min_match_score: 0.7
  notify_via: telegram
  auto_book: false  # set true to attempt booking without confirmation
```

---

## Recreation.gov API Notes

- Base URL: `https://www.recreation.gov/api`
- Key endpoints:
  - `GET /campgrounds` — search by lat/lng/radius
  - `GET /campgrounds/{id}/availability/month` — availability calendar
  - `POST /permits/...` — reservation (requires auth)
- Auth: requires account + API key (obtained via their developer program or reverse-engineered from browser)
- Rate limits: unclear, be conservative (1 req/sec)

## ReserveCalifornia Notes

- No public API — scraping required
- Site: `reservecalifornia.com`
- Uses Angular frontend with XHR calls to `calirdr.usedirect.com` — interceptable
- Hidden REST API exists (documented by community): `https://calirdr.usedirect.com/rdr/rdr/search/grid`
- Auth: session cookies, need to handle login flow

---

## Phases

### Phase 1 — MVP (Monitor + Notify)
- [ ] Recreation.gov API client
- [ ] ReserveCalifornia hidden API client
- [ ] SQLite schema for watches and availability snapshots
- [ ] Scheduler with configurable poll intervals
- [ ] Telegram bot for alerts and watch management
- [ ] YAML watch file loader
- [ ] Basic match scoring (date, size, site type)

### Phase 2 — Smart Search
- [ ] Natural language watch creation ("find me a shady site near water in Big Sur in August")
- [ ] Claude API for parsing intent → YAML watch config
- [ ] Campground quality scoring (reviews, photos, trail proximity)
- [ ] Map-based availability visualization

### Phase 3 — Auto-Book
- [ ] Playwright-based booking automation for Recreation.gov
- [ ] Secure credential storage (1Password CLI or env)
- [ ] Telegram confirmation flow before charge
- [ ] Booking success/failure tracking

---

## Open Questions

1. **Deployment target**: Fly.io (persistent, free tier), your homelab, or a Pi?
2. **Telegram bot**: New dedicated bot or reuse claude-butler's bot token?
3. **Auto-book appetite**: Full auto, or always confirm via Telegram first?
4. **Priority platforms**: Start with Recreation.gov only, or ReserveCalifornia from day 1?
5. **Hipcamp**: Worth tackling? More laid-back sites, less competition
6. **Alert threshold**: Notify on any match, or only high-score matches?

---

## Legal / ToS Considerations

- Recreation.gov ToS prohibits automated booking — risk is account suspension
- ReserveCalifornia same — scraping gray area
- Mitigation: rate limiting, human-in-loop for booking, personal use only
- Not distributing the tool publicly reduces risk significantly

---

## References

- Recreation.gov API: reverse-engineered docs in community — search GitHub
- ReserveCalifornia hidden API: `calirdr.usedirect.com` endpoints documented at [github.com/banool/auscamp](https://github.com/banool/auscamp) (Australian equivalent, same UseDirect platform)
- Prior art: [camply](https://github.com/juftin/camply) — Python, Recreation.gov focused, worth studying
- Grammy Telegram bot framework: [grammy.dev](https://grammy.dev)
