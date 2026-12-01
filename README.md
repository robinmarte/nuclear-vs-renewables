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

EIA annual data, 2001–2025, electric power sector.

| State | Nuclear share, 2001 → 2025 | Renewable share, 2001 → 2025 | Renewables passed nuclear |
|---|---|---|---|
| New York | 29% → 22% | 16% → 28% | 2021 |
| Illinois | 52% → 52% | under 0.1% → 17% | Not yet |
| Iowa | 10% → 0% | 3% → 64% | 2009 |

- **New York: renewables passed nuclear mostly because nuclear fell.** Nuclear output dropped from 44.9 to 28.4 million MWh between 2019 and 2025 as Indian Point closed. Renewables barely moved over the same years (35.5 → 36.2): wind and solar more than doubled, from 5.0 to 11.4, but hydro slipped from 30.6 to 24.9.
- **Illinois: nuclear held steady while renewables were added on top.** Nuclear stayed between about 91 and 100 million MWh every year, still half the state's power. Wind and solar grew from almost nothing to 31.8 million MWh, and solar alone went from 0.5 to 6.7 since 2021.
- **Iowa: wind replaced the state's only nuclear plant several times over.** Wind passed nuclear in 2009. In 2019, the plant's last full year, wind already produced about five times as much, and by 2025 wind alone supplied 43.6 million MWh, 60% of the state's generation.
- **The takeaway:** "renewables passed nuclear" can mean renewables grew (Iowa) or nuclear shrank (New York). Share charts alone hide which one happened, so the analysis looks at both output and share.

![Share of generation](charts/share_of_generation.png)
![Renewable mix, 2025](charts/renewable_mix_latest.png)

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
