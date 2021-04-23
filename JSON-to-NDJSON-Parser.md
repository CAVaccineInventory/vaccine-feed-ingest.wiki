# Parse `.json` to `.ndjson`

If your fetched file contains a list of json objects, like this:

```json
[
  {
    "name": "VaccinesRUs",
    "website": "https://www.vaccines-r-us.com"
  },
  {
    "name": "Ye Olde Vaccine Shoppe",
    "website": "https://the-vaccine-shoppe.com"
  }
]
```

You can use a shared parser to convert to `ndjson`! Simply add a file called `parse.yml` to your runner directory (`runners/<state>/<site>`), and set it up using the following template:

* Update `state:` to be your state's two-letter abbreviation
* Update `site:` to be the name of your runner directory (e.g., `vaccinespotter_org`)
* Set `parser:` to `json_list`

```yml
---
state: al
site: arcgis
parser: json_list
```

That's it! Test your parser by running:

```
poetry run vaccine-feed-ingest parse <state>/<site>
```

If your input file is not a list of JSON objects, the shared parser does not yet work for you. [Please update it](https://github.com/CAVaccineInventory/vaccine-feed-ingest/blob/main/vaccine_feed_ingest/runners/_shared/parse.py)!