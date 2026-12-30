<p align="center"><img src="assets/banner.svg" width="100%" alt="Trails: 24,785 API endpoints for AI agents. agentpopulation.com."></p>

# Trails API endpoints

**24,785 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 4,464 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Trails_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 24,785.

Selection rule: rows whose title contains one of these words: `trail, trails, hiking, sentier`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Trails_API_Endpoints_AgentPopulation_part01.csv.gz` | 24,785 |
| `data/Trails_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Trails_API_Services_AgentPopulation.csv` | 4,464 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization h4jNYexE41HKnu98 | services.arcgis.com | 239 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 212 |
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 208 |
| ArcGIS organization KciNm1Iv5DgViAnE | services8.arcgis.com | 195 |
| ArcGIS organization VOmdmHdlm9oTPX9a | services3.arcgis.com | 181 |
| ArcGIS organization 9ecg2KpMLcsUv1Oh | services.arcgis.com | 154 |
| ArcGIS organization nYjAANwm3YtNiTFR | services7.arcgis.com | 145 |
| U.S. Forest Service (ArcGIS Online) | services1-nocdn.arcgis.com | 130 |
| ArcGIS organization BcZYUdYklVTk714E | services1.arcgis.com | 130 |
| ArcGIS organization tblHe99qQFMcNzpC | services8.arcgis.com | 115 |

## Examples

- [Parks and Rec Bike Trail](https://siouxfalls.data.socrata.com/resource/894p-aqme.json?$limit=5) · siouxfalls.data.socrata.com · 2026-12-16
- [Appalachian Trail](https://services3.arcgis.com/4mb1fO9eRe47EZZx/arcgis/rest/services/Appalachian_Trail/FeatureServer/23/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Warren County, New Jersey (ArcGIS Online) · 2026-12-19
- [ParkServe Trails PSL Project](https://services1.arcgis.com/YdUP5V6WwzeG8T8r/arcgis/rest/services/Trail_Map_Webmap_WFL1/FeatureServer/69/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Port St. Lucie ArcGIS Online (ArcGIS Online) · 2026-12-19
- [TRAILS](https://services7.arcgis.com/xLvkBeK1kglh7jqX/arcgis/rest/services/SANDSTONE_TRAIL_WEBMAP_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization xLvkBeK1kglh7jqX · 2026-12-20
- [Enterprise/EnterpriseRecreationDataMapService / Trail Path](https://qagisservices.oakgov.com/arcgis/rest/services/Enterprise/EnterpriseRecreationDataMapService/MapServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · qagisservices.oakgov.com · 2026-12-24

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 24,584, geojson 90, xml 82, csv 29.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
