<p align="center"><img src="assets/banner.svg" width="100%" alt="Singapore: 9,809 API endpoints for AI agents. agentpopulation.com."></p>

# Singapore API endpoints

**9,809 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 16 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Singapore_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 9,809.

Selection rule: rows where `country` is `SG` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Singapore_API_Endpoints_AgentPopulation_part01.csv.gz` | 9,809 |
| `data/Singapore_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Singapore_API_Services_AgentPopulation.csv` | 16 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.gov.sg | data.gov.sg | 4,973 |
| MOE-EduGIS (ArcGIS Online) | services5.arcgis.com | 3,016 |
| data.laos.opendevelopmentmekong.net | data.laos.opendevelopmentmekong.net | 1,043 |
| Esri Singapore (ArcGIS Online) | services2.arcgis.com | 395 |
| Singapore Land Authority (ArcGIS Online) | services9.arcgis.com | 180 |
| Asian School of the Environment (ArcGIS Online) | services2.arcgis.com | 61 |
| Singapore Police Force (ArcGIS Online) | services-ap1.arcgis.com | 39 |
| CBRE APAC (ArcGIS Online) | services9.arcgis.com | 31 |
| NParks (ArcGIS Online) | services6.arcgis.com | 24 |
| LTA\_Singapore (ArcGIS Online) | services5.arcgis.com | 17 |

## Examples

- [Primary Inputs By Final Demand (Supply, Use and Input-Output Tables 2017)](https://data.gov.sg/api/action/datastore_search?resource_id=d_000598f9f69718ffd6c77ae367a5d84f&limit=5) · data.gov.sg · 2026-12-16
- [Fares for Feeder Bus Services (Cents) (Effective 27 December 2025)](https://data.gov.sg/api/action/datastore_search?resource_id=d_5c9bcc72089fb094f654ebf10854feda&limit=5) · data.gov.sg · 2026-12-16
- [Resident Population Aged 15 Years and Over by Age Group, Marital Status, Sex and](https://data.gov.sg/api/action/datastore_search?resource_id=d_b9f5dbd6aa0e61c9fa11613fa9c96d43&limit=5) · data.gov.sg · 2026-12-16
- [Florists (Proximity)](https://services5.arcgis.com/XqaKEQIgV03geG0E/arcgis/rest/services/Florists_%28Proximity%29/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · MOE-EduGIS (ArcGIS Online) · 2026-12-17
- [Routes](https://services5.arcgis.com/XqaKEQIgV03geG0E/arcgis/rest/services/B2G2_2Gr_Group1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · MOE-EduGIS (ArcGIS Online) · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 9,806, geojson 3.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
