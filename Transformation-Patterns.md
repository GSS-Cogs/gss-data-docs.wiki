## Multiple tabs

We often have spreadsheets with multiple tabs, where each tab is a slice through the dataset with some dimensions held constant. When each tab has a bespoke structure, we end up wanting to split the transformation such that each tab has its own dedicated transformation script that we can step through and check that we're picking up the right structure.

The convention is that the main entry point for a transformation is called `main.py`. This script is responsible for starting from the given landing page, scraping that page to find the location of the latest spreadsheet, downloading the spreadsheet and presenting it as a Databaker object encapsulating the spreadsheet tabs.

The main transformation then needs to call out to transformation scripts that can deal with each tab, so we generally loop through the tabs and use the iPython `%run` command to call these scripts in turn and concatenate their results into one long Tidy table of observations.

While developing these per-tab transformations, it makes sense to be able to run them in isolation without having to run the main transformation and all the other transformations while we're just concentrating on a single tab. To achieve this, we typically copy the scrape, download and databaker processing steps inside a `is_interactive()` guard, e.g.:

```
from gssutils import *
if is_interactive():
  scraper = Scraper('https://www.gov.uk/government/statistics/substance-misuse-treatment-for-young-people-statistics-2017-to-2018')
  dist = scraper.distribution(title=lambda t: t.startswith('Data tables'))
  tabs = {tab.name: tab for tab in dist.as_databaker()}
tab = tabs['6.1.1 Trends of Age']
```

This `is_interactive()` condition will only run when we're working on the script in isolation, not when the script is called from the main transformation. Note that the final line, `tab = tabs['6.1.1 Trends of Age']` is outside the condition, so will always be run: either `main.py` sets up the `tabs` object, or if running in isolation, the `is_interactive()` part will set it up for us.
## Drop non-numeric values

```
import numpy as np
table.drop(table.index[~tidy['Value'].map(np.isreal)], inplace=True)
```

## Ensure robust transform by starting from a cell that won't change much

```
topleft = tab.filter('World Total')
```

## Data markers

## Confidence intervals

## Missing attributes

## Nil observations

## Use notation rather than label

```
table['Some dimension'] = table['Some dimension'].map(pathify)
```

## Drop duplicates before output

In order to catch issues where some combination of dimension values (a coordinate) might erroneously have multiple measured values, we can first drop any duplicate rows in the Tidied table, and then use CSVW validation to check for uniqueness of the values for the dimensions/measures (disregarding attributes).

```
table.drop_duplicates().to_csv...
```

## Lookup hierarchical dimensions

## Multiple tables on one sheet

## Implicit dimensions

A table in a spreadsheet is typically a two-dimensional slice through the underlying hypercube and can often be thought
of as a "summary" face of the hypercube, with the other dimensions hidden and usually totalled up via their top concept (total, all-ages, the-world, etc.)

When we go through the tabs in a spreadsheet to create the eventual data cube, we need to work out which dimensions are implicitly fixed on each tab and what their top concept is...  e.g.

```
t1['Age'] = 'All'
t2['Country'] = 'World'
...
tidy = pd.concat([t1, t2])
```

## Categories

Pandas allows us to convert columns to use the "categorical" type. Behind the scenes, this goes through a column and for
each unique string, replaces it with a unique integer and creates a lookup table from the integers to the original strings.

Since most of the time Pandas is working on in-memory tables, this can hugely reduce the memory requirements and can
also speed up dealing with codelists, converting to notations and dealing with typo issues.

## Dimension values split over multiple cells

Sometimes dimension values can be quite long and are formatted either by merging a few cells, or by splitting the label
over multiple cells.

Where the labels are split over multiple cells, we need to re-write one of the cells and remove the other cells from the
dimension lookup...


### Tidy data
* Source data Format – xls, xlsx, flat, Odf, Text, odata
* The columns headers are composed of the possible values
* Variables are stored in both rows and columns 
* Multiple variables stored in one column
* Columns contain multiple values eg: sex and age
* Mixture of zeros and missing values NaN
* Multiple types of observational units are stored in the same table
* The data is spread across multiple tables/files
* Data in various tabs, variation in data format, terminology, repetitive data
* Different labels with similar meaning
* Release Date eg: 09/11/2017 in data (not data of the year) - Tab name as year
* Labels and codes

### Challenges

### Source files 
* specific sheet issues in tabs
* Date format – Various
* CI intervals – missing 
* Duplicates
* Typo errors
### reference data/meta data 
* Code list
* Missing data
### issues to make sense of data
* String modifications
* Labels -notation

