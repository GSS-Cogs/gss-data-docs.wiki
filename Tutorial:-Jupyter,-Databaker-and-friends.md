* Start with JuputerHub
* Use a pre-prepared Dataset Card with dimensions
* Use gss-utils to start with the landing page and select a spreadsheet for downloading.
* Use a spreadsheet that needs Databaker
* For each sheet:
  * Identify dimensions, create a “bag” and HDim
  * Identify observations, create a “bag”
  * Create a ConversionSegment and show preview
  * Dump into a pandas DataFrame
* Show how to tidy the resulting DataFrame:
  * Convert labels using pathify
* Output DataFrame (deduplicated)
* Generate and output Metadata (adding family and theme)
* Generate and output CSV Schema
* Results should be out/observations.csv, out/observations.csv-schema.json and out/dataset.trig
