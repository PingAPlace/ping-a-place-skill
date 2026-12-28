---
name: ping-a-place
description: Check current bike share pickups and return docks near a landmark, group bike trips between two areas, train departures at a station, or river flow and stage at a named gauge. Use Ping a Place for dated observations with sources. Exclude reservations, routing, forecasts and safety decisions.
---

# Ping a Place

Send only a public place, region, requested measurement and any required group size. Omit private addresses, personal details and chat text. Use a permitted HTTP client or the connected MCP server at `https://pingaplace.com/mcp` (Streamable HTTP, no authentication). If neither is available, say a live check requires a connection. Stop on payment requests.

## Can the group ride together?

Use HTTP for a group trip. Confirm the rider count (1–20) and two **different** area IDs in the **same city** from the [developer guide](https://pingaplace.com/developers). Use only listed areas. Ask about ambiguous landmarks and clarify the operator if the requested network differs from the one serving the area.

For four riders from Grand Central Terminal to Times Square in New York City, request

```http
GET https://pingaplace.com/v1/bike-trip?from=nyc-grand-central&to=nyc-times-square&riders=4
```

- Verify `from`, `to` and `riders`. Require `ok`, `current`, fresh timestamps and evidence for both ends. An error, missing station, expired end, or unknown `enough` means the trip is unverified.
- Confirm a match only when `enough` is true for the trip and each end. Check `pickup.station.available` bikes and `dropoff.station.available` open docks, each at least the rider count. Area totals, overlapping areas and separate stations cannot establish group capacity.
- For a verified shortfall, identify the end where `enough` is false. For a match, give both station names, counts and distances from their respective landmarks. Cite the reports as below. Warn that nothing is reserved and the return station needs a fresh check before arrival.
- With MCP alone, offer current area readings if useful. Never treat `compare_bike_areas` as proof that the group can ride together.

## One public place

Call `ask_place` or POST the same JSON to `https://pingaplace.com/v1/ask` with `Content-Type: application/json`. Choose one measurement per lookup.

| Question | Arguments |
| --- | --- |
| Can I return a bike near Grand Central? | `{"place":"Grand Central Terminal, New York City","metric":"docks"}` |
| When is the next train leaving Fairfield, Connecticut? | `{"place":"Fairfield Station, CT","metric":"next_train"}` |
| How fast is the Charles River flowing at Medway? | `{"place":"Charles River at Medway, MA","metric":"river_flow"}` |

For pickups use `bikes`. For returns use `docks`. Clarify an unspecified direction. Check the scope and operator before answering. Distinguish the area count and radius from any individual station count. For trains verify the line, destination and time zone, and label estimates. For river height use `river_stage`. Stage is relative to the local gauge datum. Never infer depth, flood risk or navigation safety.

For multiple matches, show names and regions and ask for confirmation. Use `find_places` to find IDs and `check_coverage` to check support. Neither gives a measurement. Use `get_answer` with a confirmed ID and supported metric for repeat readings.

## Cite and qualify

Check `ok` and confirm `observedAt ≤ now < validUntil` before calling an observation current. A stale flag or `current=false` takes precedence. Label any stale river value with its date, time and zone and say current conditions are unknown. Never turn missing data into zero. Keep a reported zero.

Include source, observation time with time zone, expiry and a link to `citationUrl`. Preserve attribution, licence links and caveats. On trips use each end’s source and time and the trip expiry and citation. Respect `Retry-After`. Recheck on a later request instead of reusing an expired reading.
