# Ping a Place agent skill

**Can four riders pick up bikes near Grand Central and return them together near Times Square?** An area can have enough bikes in total and still lack a single station that fits the group. This skill teaches an agent to check one pickup station and one return station, cite each report and explain when the answer is unknown.

It also covers single-place bike counts, train departures and river gauges. [Read the complete skill](skills/ping-a-place/SKILL.md) before installing. The package contains Markdown only.

## Install in a project

With Node.js and npm installed, preview the files before installing the named skill in your project.

```sh
npx skills add PingAPlace/ping-a-place-skill --list
npx skills add PingAPlace/ping-a-place-skill --skill ping-a-place
npx skills list
```

To find this skill on [Skills.sh](https://skills.sh/), run `npx skills find ping-a-place`. Check the source is `PingAPlace/ping-a-place-skill`. The direct install can work before search indexing finishes.

The [hosted skill](https://pingaplace.com/.well-known/agent-skills/ping-a-place/SKILL.md) has wider coverage and shares this skill’s name. Choose one source per project to avoid overwriting it. Preview the hosted option with `npx skills add pingaplace.com --list`. See the [CLI guide](https://www.skills.sh/docs/cli) for installation and telemetry settings.

## Get a reading

Installation adds instructions. Live requests also need authorized HTTP access or a separately configured [MCP connection](https://pingaplace.com/connect). The MCP server uses Streamable HTTP at `https://pingaplace.com/mcp` with no authentication. Use direct HTTP for the group trip.

Try a test request in a POSIX shell. The header marks the request as a test. Omit it from genuine user lookups.

```sh
curl -sS -H 'X-PingAPlace-Test: 1' 'https://pingaplace.com/v1/bike-trip?from=nyc-grand-central&to=nyc-times-square&riders=4'
```

Check `current`, `enough`, `pickup.station`, `dropoff.station` and `validUntil`. Each station must independently cover four riders. Report the source at each end, observation times and expiry, link the returned citation and advise a recheck before returning. Nothing is reserved. A missing report leaves the trip unverified.

For one station area or gauge, try these questions with your agent.

- “Which station has open return docks near Grand Central Terminal in New York right now?”
- “What’s the next estimated train departure from Fairfield Station, CT?”
- “What was the last flow reading on the Charles River at Medway, Massachusetts, and is it current?”

Use public places and measurements only. Keep personal information and private chat text out of requests.

[Developer examples](https://pingaplace.com/developers) · [Data quality](https://pingaplace.com/methodology) · [Privacy](https://pingaplace.com/privacy) · [Terms](https://pingaplace.com/terms) · [Support](https://pingaplace.com/agent-kit#help)
