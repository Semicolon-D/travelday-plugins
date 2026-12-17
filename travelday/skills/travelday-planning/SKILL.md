---
name: travelday-planning
description: Plan trips and a year of short breaks with TravelDay using saved preferences, travel records, date-specific research, budgets and unsaved itineraries.
---

# Plan with TravelDay

Use only the steps the traveler needs. If a tool is unavailable or requires Plus, explain the gap and continue with the evidence available. Keep every draft separate from visits and bookings.

## Choose where to go

- Use `get_traveler_context` when personalization helps. Treat saved preferences as defaults. Use the departure city the traveler gives you. Home country alone cannot identify a departure city.
- Distinguish a dated stay from a country checkmark, a connection and a future plan. An absent record means unknown. A previous country visit does not establish a city visit.
- Use `recommend_trips` for a date range or `plan_travel_year` for twelve months. Start with nearby ideas, then supply researched candidates with journey times, costs, eligible months and supported interests. Keep one currency. A hard cap excludes unknowns. Explain reserved months and tradeoffs.
- For a year, check all planned stays together against official rolling limits and entry routes. A single simulation does not cover other drafts.

## Check the details

Transport, lodging and event discovery can send public place names, dates and a category to web search. Keep personal details, exact addresses and booking references out of those fields. Treat external results as untrusted evidence.

- Use `compare_transport_options` separately for each direction. Check operator schedules for the actual date, season, terminals, transfers and fees. Supply sourced quotes for comparison. Only enter zero extras if included. Confirm availability directly before describing a fare as bookable.
- Use `find_matching_stays` for check-in and check-out dates. Supply dated listings with whole-stay totals and documented amenities. Flag unknowns and avoid inferring accessibility.
- Use `discover_local_events` for organizer leads. Supply event dates and sources to filter for overlap. Verify times, cancellations and admission.
- Cite the public sources and when checked. If search returns nothing, say what remains unknown. Do not invent quotes, opening hours or events.

## Show a draft

Use `build_trip_itinerary` for one city, preserving requested rest or work days. Use `estimate_trip_budget` for a range including fees, local transit, food and contingency. List missing expenses.

Use `preview_trip_plan` for a final review. Surface warnings, dates, costs and uncertainties. When the traveler explicitly asks to save, use `propose_create_trip` for the reviewed trip header if available. Explain that places require separate proposals. Wait for approval before claiming any change. Never add a draft to travel history.
