# Tour Guide

Everything a tour needs, in one place: show prep with each venue, the crew and who's on which show, a daily schedule and run of show on every phone, guest lists, the merch table and the money at the end of the night.

Part of [Everyone](https://github.com/everyonesradio). Open source, and set up for each tour team: your deal types, your branding, your data.

## Who it's for

Tour managers, artist managers, booking agents, merch sellers, and venues that want their own copy.

## What it does

**Shows**
- One record per show with everyone involved: the venue, promoter, band, crew, guests and any client.
- Each show moves through the same stages: hold, confirmed, advance, show day, settle, done.
- A checklist per show with an owner and a due date for each task.
- Templates: start a show from the last one, with its checklist, run of show and crew already in place.

**Advance**
- One shared page per show, filled in with the venue: contacts, load-in, set times, hospitality, tech and parking.
- Status per show (not started, sent, confirmed) and a tour view that shows what's missing.
- A venue and hotel directory that fills itself in as the tour goes, so the next run starts with what you learned.

**Band & crew**
- A roster of everyone you work with, with roles and past shows.
- Ask people if they're free for a run of dates; they answer from their phone.
- Call times per person. If someone can't make it, they say so in the app and the spot opens up again.
- A warning when someone is booked on two shows at once.
- Crew pay: what each person is owed per show, and when it was paid. A record, not payroll.
- Crew never need an account they pay for.

**Run of show**
- Timed cues for the night, on every phone, updated live when something changes.
- Setlists per show, shared with the band and the desk.

**Day sheets**
- Generated from the show prep and readable on any phone, offline included.
- Times in the venue's local time zone, plus travel, hotel and notes.

**Guest list**
- Requests from the band and crew, a cap per show, and a door view to check guests in.
- Export the list after each show.

**Merch table**
- Stock per item and size, counted in and out at each show.
- An offline point of sale, with or without a card reader.
- Works out the venue's cut of merch sales.
- Optional email signup at checkout, exported as CSV for your own mailing tool.
- An end-of-tour report: sales by city, item and size.

**Settlement**
- A calculator for door deals, guarantees, versus deals and splits after costs, with merch counted in.
- A settlement sheet both sides can sign off at the end of the night.

**Exports**
- Advance packet, day sheet, run of show, setlist and crew list as PDFs.
- A calendar feed for each person with their own call times.
- Everything as CSV.

## Data sources

- **Event APIs** (Songkick, Bandsintown, setlist.fm) for importing dates and setlists, listed in the [Music API Index](https://github.com/everyonesradio/community).
- **Spreadsheets** and CSV exports from other tour tools, so a team can move over without retyping a tour.
- **An agent interface (MCP).** An assistant can read the tour and update it: "What time is load-in in Denver?", "Add Sam to the guest list for Friday."

## Not for

Ticketing, payroll, or a marketplace for hiring crew. Tour Guide works with the people you already tour with.

## Principles

- **Offline first.** Venues have bad signal.
- **The tour team owns the data.** Export everything, any time.
- **Small and plain.** A tour manager should be able to use it at 2am in a parking lot.

## Status

Scoping. The first build is show prep and day sheets.

## License

MIT
