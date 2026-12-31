<p align="center"><img src="assets/banner.svg" width="100%" alt="erddap.griidc.org: 10,244 API endpoints for AI agents. agentpopulation.com."></p>

# erddap.griidc.org API endpoints

**10,244 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/erddap_griidc_org_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 10,244.

Selection rule: rows of one service, `erddap.griidc.org` (https://erddap.griidc.org); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/erddap_griidc_org_API_Endpoints_AgentPopulation_part01.csv.gz` | 10,244 |
| `data/erddap_griidc_org_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/erddap_griidc_org_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| erddap.griidc.org | erddap.griidc.org | 10,244 |

## Examples

- ["Profile - R1.x132.134.0001 - EN515\_003\_11\_downcast - 27.36N, 90.56W - 2012-09-0](https://erddap.griidc.org/erddap/info/R1_x132_134_0001_EN515_003_11_downcast/index.json) · erddap.griidc.org · 2026-12-16
- ["Profile - R5.x275.000.0003 - ema-7940-0023-raw - 28.84N, 88.26W - 2017-05-05"](https://erddap.griidc.org/erddap/info/R5_x275_000_0003_ema_7940_0023_raw/index.json) · erddap.griidc.org · 2026-12-16
- ["Profile - R5.x275.281.0001 - ema-7943-0227-QC - -86.51N, -29.0W - 2017-09-17"](https://erddap.griidc.org/erddap/info/R5_x275_281_0001_ema_7943_0227_QC/index.json) · erddap.griidc.org · 2026-12-16
- [Profile - R1.x137.131.0003 - PE1315T07701 - 27.72N, 89.96W - 2012-12-11](https://erddap.griidc.org/erddap/info/R1_x137_131_0003_PE1315T07701/index.json) · erddap.griidc.org · 2026-12-25
- [TimeSeries - R4\_x260\_204\_0032 - ppod\_BottomPressure\_BottomTemperature\_1Hz\_M5 - 3](https://erddap.griidc.org/erddap/info/R4_x260_204_0032_ppod_BottomPressure_BottomTemperature_1Hz_M5/index.json) · erddap.griidc.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 10,244.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
