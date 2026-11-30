# Refuges.info: 3,400 Mountain Huts in France (CC BY-SA)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/refuges-info-fr) ![Licence](https://img.shields.io/badge/licence-CC_BY_SA-blue) ![Records](https://img.shields.io/badge/records-3%2C483-green)

Search 3,483 mountain refuges, huts and shelters of France from Refuges.info: coordinates, elevation, type, staffed or not, capacity. Embedded data, no scraping, pay per record. Share-alike licence.

## What you get
- **3,483 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [Refuges.info: 3,400 Mountain Huts in France (CC BY-SA) on Apify](https://apify.com/phonic_lily/refuges-info-fr).

## One record
```json
{
  "id": "ri3752",
  "name": "Cal Pelo",
  "lat": 42.96739,
  "lon": -1.00914,
  "elevation_m": 1420,
  "refuge_type": "cabane non gardée",
  "gardien": false,
  "capacity": 8
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/refuges-info-fr').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~refuges-info-fr/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `id` | Refuges.info identifier prefixed ri. |
| `name` | Name as tagged in OpenStreetMap. |
| `lat` | Latitude, decimal degrees. |
| `lon` | Longitude, decimal degrees. |
| `elevation_m` | Elevation in metres as tagged in OSM, null if untagged. |
| `refuge_type` | Refuges.info type (cabane non gardee, refuge garde, gite d etape...). |
| `gardien` | True when the place is staffed (gardien), as classified by Refuges.info. |
| `capacity` | Places, null if not given. |

## Data, licence and attribution
Refuges.info (https://www.refuges.info), contributors, licence CC BY-SA. ShareAlike applies: derivatives must be shared under the same licence and credit Refuges.info. Photos and comments are NOT included. The licence version is not recorded in our inventory: check refuges.info for the exact version. Null means the source gives no value; it is never 0.

**Licence:** CC BY-SA (Refuges.info contributors)

**Attribution:** Source: Refuges.info and its contributors, licence CC BY-SA. ShareAlike: any database or work you derive from this dataset must be published under CC BY-SA with the same credit.

Share-alike: this sample is a derivative database. It stays under the licence above (CC BY-SA (Refuges.info contributors)); any adapted copy must keep the same terms and credit the source.

Snapshot date: 2026-11. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Related
Rankings of French mountain peaks, passes, climbing and via ferrata routes are browsable on [Arete Atlas (arete-atlas.com)](https://arete-atlas.com/).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/refuges-info-fr.html](https://adminglobalcostdata.github.io/datasets/refuges-info-fr.html).

Same theme:
- [Peaks, Passes & Viewpoints: DE AT CH FR (OSM+IGN)](https://github.com/adminglobalcostdata/alps-peaks-and-passes)
- [Alpine Huts & Refuges: DE AT CH FR (OSM)](https://github.com/adminglobalcostdata/alps-huts-and-refuges)
