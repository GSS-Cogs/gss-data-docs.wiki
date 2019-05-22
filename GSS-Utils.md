A Python package developed to support gathering data and metadata for a datasets, ready for transformation and output.

Notes:

* Need to describe the API.
* The starting point for a new dataset is a "landing page" URL.
* gss-utils includes a `Scraper` that takes this URL and gathers metadata about the dataset, including where to fetch the various distributions (spreadsheets, etc)
* Scrapers have been developed for a few different stats publishers including ONS, gov.uk, Stats Wales, PHE, HMRC, ISD Scotland, gov.scot, NHS digital, NISRA and NR Scotland.
* Scrapers are "plugins" that match a set of URLs and new scrapers will need to be written for sites not in the list.
* Scrapers are responsible for gathering the metadata, choosing and fetching the data (e.g. spreadsheets), converting to Databaker or Pandas, and outputting the metadata as RDF.
* Other utilities include: CSVW schema creation; `pathify` for turning labels into codes; "monkey patches" to Databaker.
* See https://ci.floop.org.uk/job/GSS_data/job/gss-utils/lastCompletedBuild/cucumber-html-reports/overview-features.html for BDD features