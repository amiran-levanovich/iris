# Iris

Iris is a property operations platform for small hotels: manage properties and
their rooms, book and track guest reservations through their full lifecycle,
and log maintenance issues that take rooms out of service.

This repo is 100% built with AI — a playground project, not a "real" product.
The point wasn't the hotel domain; it was figuring out how to work with an AI
coding agent well: how to set up a project so the agent has the right
guardrails, how to steer it toward good design instead of just accepting the
first thing it writes, which prompting/review tactics actually hold up over a
multi-feature codebase, and how far a harness (skills, sub-agents, structured
design docs) can go in keeping a fully AI-written codebase coherent.

## Core domains

- **Properties & Rooms** — the inventory staff manage: hotels and the rooms
  inside them.
- **Guests & Reservations** — the booking core, linking guests to rooms for a
  stay period, with lifecycle actions (check in, check out, cancel) and a
  reference code (e.g. `A3F9K2`) shown instead of the raw ID.
- **Reservations Console & Booking** — a tabbed property view: a filterable,
  searchable reservations list with a "today's movements" strip (arrivals /
  departures / in-house), plus a housekeeping tab showing per-room state.
- **Reservation Detail & Activity Log** — a full reservation show page with
  guest and room info, and a unified activity log recording reschedules, room
  moves, rate changes, and staff comments.
- **Maintenance Requests** — track issues per room through a lifecycle (open →
  in progress → resolved, or cancelled). An open request takes the room out
  of service until resolved.

See `.lattice/context/` for the design history and decisions behind each
feature, and `.lattice/context/backlog.md` for deliberately deferred work.

## Stack

- Ruby 3.4.9 / Rails ~> 8.1
- SQLite (via `solid_cache`, `solid_queue`, `solid_cable` for cache/jobs/cable)
- Hotwire (Turbo + Stimulus), Propshaft, importmap — no JS bundler
- Plain CSS (no framework)
- `aasm` for lifecycle state machines (reservations, maintenance requests)
- Session-based auth with `bcrypt`

## Setup

```bash
bin/setup
```

This installs gems, prepares the database (`bin/rails db:prepare`), and
clears logs/tmp. Pass `--reset` to reset the database, or `--skip-server` to
skip launching the dev server at the end.

## Running the app

```bash
bin/rails server
```

Always run on port 3000 (the default) rather than switching ports if it's
already in use — kill the stale process first.

## Running tests

```bash
bin/rails db:test:prepare   # first time / after schema changes
bundle exec rspec
```

Tests use RSpec + FactoryBot (see `spec/factories`) and Capybara/Selenium for
system specs.

## Linting & security

```bash
bin/rubocop        # Omakase Ruby style (rubocop-rails-omakase)
bin/brakeman        # static security analysis
bundle exec bundler-audit check --update
```

## Architecture notes

- Rails MVC+: queries live as scopes/model methods, associations are
  preloaded to avoid N+1s, controllers stay thin.
- All user-facing strings go through I18n (`config/locales/en.yml`).
- Derived data (availability, occupancy, movements) is computed from
  reservations, never stored redundantly.

See `.lattice/standards/architecture.md` and `.lattice/standards/ddd-principles.md`
for the full conventions this codebase follows.
