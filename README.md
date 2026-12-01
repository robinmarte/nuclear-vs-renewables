# Nuclear vs. Renewables

**Question:** In three states that took very different paths, how has nuclear power's share of electricity changed against wind, solar and hydro since 2001, and do the turning points line up with state policy and plant closures?

| State | Why it's here |
|---|---|
| New York | Closed Indian Point (2020–21) while chasing a 70%-renewable-by-2030 target |
| Illinois | The country's largest nuclear fleet, kept open by state law while renewables grew |
| Iowa | Wind-heavy grid; its only nuclear plant, Duane Arnold, shut down in 2020 |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RobinMarte/nuclear-vs-renewables/blob/main/NuclearVsRenewables.ipynb)

![Nuclear vs. renewable generation by state](charts/nuclear_vs_renewables.png)

## Findings

<!-- FILL FROM data/summary.csv AFTER THE REAL EIA RUN. Do not publish until these are real numbers. -->
- **New York:** …
- **Illinois:** …
- **Iowa:** …

## Approach

1. **Pull** annual net generation from the EIA API v2 (`electricity/electric-power-operational-data`, electric power sector), paginated, and cache the raw response to `data/`.
2. **Validate** before analysis: expected fuel codes present, one unit throughout, no duplicate state-year-fuel rows, year coverage printed per state, and a check that the parts never exceed the total.
3. **Reshape** to one row per state and year; compute nuclear and renewable shares of total generation.
4. **Measure:** growth rate (CAGR) for renewables, share change from first to latest year, and the year renewables first out-generated nuclear.
5. **Chart** the trends with policy and closure dates marked, the share of generation, and the latest-year renewable mix.

## Run it

- **No key needed:** the cleaned data is committed in `data/`, so the notebook runs from the cache.
- **Fresh pull:** get a free key at <https://www.eia.gov/opendata/>, set it as the `EIA_API_KEY` environment variable (or a Colab secret of the same name), delete `data/eia_generation_raw.csv`, and run all cells. The key is never written into the notebook.

```bash
pip install -r requirements.txt
jupyter notebook NuclearVsRenewables.ipynb
```

## Limitations

- Lines on a chart near a policy date show timing, not cause.
- Electric power sector only: rooftop and other small-scale solar are not counted.
- Generation is not consumption; states import and export power.
- Hydro output swings with rainfall, so single years can mislead.
- Three states are a comparison, not a national picture.

## Skills shown

REST API pagination · data validation · pandas reshaping · growth and share metrics · Matplotlib · writing up results with their limits

*Data: U.S. Energy Information Administration.*
