# Neptun — marine data API clients

Two tiny clients for the [Neptun marine data API](https://neptun.marine-api.com/) — tides, tidal
currents, navigational warnings (as JSON or IHO S-124), water level gauges, locks and harbour shelter,
from one key.

No framework, no build step. Copy one into your project and delete what you don't need.

**Free tier:** 1,000 calls/month for development and non-commercial use, all endpoints, no card
required — [get a key](https://neptun.marine-api.com/#pricing).

| File | Runtime |
|---|---|
| [`neptun.py`](neptun.py) | Python 3.9+, `requests` |
| [`neptun.mjs`](neptun.mjs) | Node 18+, no dependencies |

## Quick start

```bash
export NEPTUN_KEY=mapi_...      # free key: https://neptun.marine-api.com/#pricing

python neptun.py
node neptun.mjs
```

```python
from neptun import Neptun

n = Neptun()
tide = n.tides(54.3233, 10.1394)          # Kiel
for e in tide["extremes"][:4]:
    print(e["typ"], e["hoehe"], "m")
```

## Endpoints

| Method | Endpoint | What you get |
|---|---|---|
| `tides(lat, lon)` | `/v1/tides` | Height, high/low water — worldwide; official predictions (LINZ, NOAA, Rijkswaterstaat, BSH) where they exist, FES2022b elsewhere |
| `currents(lat, lon)` | `/v1/currents` | Set & drift — worldwide; NOAA current stations and SHOM atlases where they exist, FES2014a elsewhere |
| `levels(lat, lon)` | `/v1/levels` | Measured water level, waves, sea temperature — 1,200+ stations from 10 official networks |
| `warnings(lat, lon)` | `/v1/warnings` | Navigational warnings from 100+ official sources worldwide (current list: [coverage](https://neptun.marine-api.com/coverage/)), geolocated, de-duplicated and translated |
| `warnings_s124(lat, lon)` | `/v1/warnings/s124` | The same warnings as an IHO S-124 exchange set (ZIP, signed per S-100 Part 15) — [access on request](https://neptun.marine-api.com/s124/) |
| `locks(lat, lon)` | `/v1/locks` | 3,300+ European locks with dimensions, VHF channel and operating hours |
| `shelter(lat, lon)` | `/v1/shelter` | Harbour shelter per wind direction for 24,000+ harbours — plans from Pro |
| `me()` | `/v1/me` | Plan, scopes, quota — costs no quota |

Which endpoints a key may call depends on its plan: <https://neptun.marine-api.com/pricing/>.
The JavaScript client names the S-124 method `warningsS124`.

Full reference: <https://neptun.marine-api.com/docs/> ·
Coverage and freshness per source: <https://neptun.marine-api.com/coverage/> ·
Machine-readable spec: <https://neptun.marine-api.com/openapi.json>

## Navigational warnings: what each notice tells you

Since 29 October 2026 notices come from a new processing pipeline. Nothing was removed — existing
fields keep their meaning — but three normalised fields are now filled for every source:

| Field | Values | Meaning |
|---|---|---|
| `kind` | `closure`, `works`, `event`, `military_exercise`, `search_and_rescue`, `aids_to_navigation`, `obstruction`, `water_level`, `structure`, `traffic_rule`, `security`, `other` | one classification across all sources |
| `validity` | `fixed`, `indefinite`, `unknown` | has an end date / until further notice |
| `position` | `exact`, `text`, `waterway_km`, `seamark`, `place`, `area`, `water`, `none` | where the coordinate comes from — `exact` is published by the source; `place`, `area` and `water` (moved into the nearest water) are approximations, also flagged by `coarse: true` |

Use `position` to decide how precisely to draw a notice: a point for `exact`/`text`/`waterway_km`/`seamark`,
a wider marker for `place`/`area`. Details: <https://neptun.marine-api.com/docs/warnings/>

## IHO S-124

`warnings_s124()` returns a ZIP with one S-100 exchange set: `S100_ROOT/CATALOG.XML`, `CATALOG.SIGN` and one
GML dataset per warning (`S-124/DATASET_FILES/NPTN/124NPTN….GML`), validated against the IHO S-124 2.0.0
schema. Neptun signs as a distributor, never in an authority's name; the issuing authority is named in
`agencyResponsibleForProduction`. Sample package and certificates: <https://neptun.marine-api.com/s124/>

```python
open("warnings.zip", "wb").write(n.warnings_s124(-33.86, 151.21, radius=200))
```

## The two responses that matter in practice

Both clients handle these, because you will meet them:

- **`429`** — monthly quota exhausted *or* the per-minute rate limit. The `Retry-After` header says
  how long to wait.
- **`403`** — the key is valid but has no scope for that endpoint. Scopes come with the plan.

## Attribution is required

Every response carries an `attribution` field. The data providers' licences require you to carry it
through wherever you display or process the data — in particular
`FES2022b/FES2014a — © CNES/AVISO/LEGOS` for modelled tides and currents, and the respective
national publishers for official predictions, gauges, warnings and locks.

## Not for navigation

Neptun delivers values derived from models and official sources. They are **not intended for
navigation or safety-critical decisions at sea** and do not replace official charts, tide tables or
warning messages — in particular, they do not replace the reception of navigational warnings via
NAVTEX/GMDSS.

## Licence

MIT — see [LICENSE](LICENSE). The licence covers *this client code*, not the data delivered by the
API; for the data see the attribution note above and the
[terms](https://neptun.marine-api.com/terms.html).
