# ats-scanner

A zero-token, local-first job scanner that queries public ATS JSON APIs
(Greenhouse, Ashby, Lever, Workday, and more) directly. No LLM tokens, and no
browser needed for the core scan. Point it at companies or sweep the whole ATS
universe, filter by title and location, and get fresh postings.

## Attribution

This is a vendored subset of [santifer/career-ops](https://github.com/santifer/career-ops)
(MIT, copyright Santiago Fernandez de Valderrama). It includes only the ATS
scanner and its providers. See [NOTICE](./NOTICE) and [LICENSE](./LICENSE).

## Install

```bash
npm install
```

The `playwright` browser is optional and only used for `--verify` liveness
checks. Skip its download with `npm install --ignore-scripts`.

## Usage

```bash
cp portals.example.yml portals.yml
# edit portals.yml: set title_filter.positive to your target roles,
# location_filter to your geos, and tracked_companies to the boards you watch.

node scan.mjs --dry-run            # preview matches without writing
node scan.mjs                      # write matches to data/pipeline.md
node scan-ats-full.mjs --since 7   # sweep the whole ATS universe, last 7 days
```

## What it scans

Greenhouse, Ashby, Lever, Workday, Workable, SmartRecruiters, Recruitee,
BambooHR, Breezy, plus board feeds (RemoteOK, Remotive, Working Nomads, and
others). See `providers/`.

## License

MIT. See [LICENSE](./LICENSE).
