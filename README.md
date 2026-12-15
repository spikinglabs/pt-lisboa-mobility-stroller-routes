# pt-lisboa-mobility-stroller-routes

**Lisbon stroller routes.** How steep and how rough the walk is to family places in Lisbon.
Part of [Wayfacts](https://github.com/spikinglabs/wayfacts-catalog): open data that makes
life decisions in Europe easier.

- **Decision it helps with:** "Can we walk there with a stroller, or do we take the tram,
  the lift or a carrier?"
- **Status:** plan only. No data yet.

## Why this is new data

Lisbon is built on hills, with steps and polished stone pavements (calçada). Maps give a
walking time, not how hard the walk is with a stroller. Nobody publishes that as a table.

## Planned records

One record per pair of start point and place:

| Field | Meaning |
| --- | --- |
| `from_id`, `from_name` | Start: a metro or train station, or a tram or bus stop |
| `to_id`, `to_name` | A place from `pt-lisboa-places-playgrounds` or a venue from `pt-lisboa-events-family` |
| `distance_m` | Length of the walking route |
| `climb_m`, `descent_m` | Total metres up and down |
| `max_slope_pct` | Steepest 20 m stretch |
| `steps` | Whether the route uses steps, and how many flights |
| `surface` | Share of the route on smooth paving, cobbles or unpaved ground |
| `stroller_grade` | easy, moderate, hard or steps, from the fields above by a published rule |

## Planned sources

- Walking network, steps and surfaces: OpenStreetMap (ODbL).
- Heights: an open elevation model (Copernicus DEM GLO-30, free to reuse with credit), or the
  city's own height data if it is finer.
- Stops and stations: the operators' open GTFS feeds.

The export would be under ODbL because it is derived from OpenStreetMap.

## How it will be built

Unlike the other Wayfacts datasets this is computed, not collected: a small script reads the
sources above, routes each pair and writes the table. It runs on GitHub Actions when the
places list changes. The grading rule and the script live in this repo so anyone can check
them.

## Open questions

- Which elevation data is fine enough for 20 m stretches on narrow streets.
- How to check the grades against reality: a few routes walked with a stroller in Lisbon.

## Secrets

This repo is public and holds no secrets.
