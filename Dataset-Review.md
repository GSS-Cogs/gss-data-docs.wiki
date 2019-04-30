This wiki page provides a high level overview of a dataset review process.

## What's involved in a dataset review?

In the context of [GSS PMD (Publish My Data)](http://gss-data.org.uk/home) platform, reviewing a dataset involves examining the dataset including it's columns, observation values and metadata and establishing how the data should be transformed in order to be converted to an [RDF data cube](https://www.w3.org/TR/vocab-data-cube/). 
The cube spec is built around the use of [dimensions, attributes and measures](https://www.w3.org/TR/vocab-data-cube/#dsd-dimensions) and during the dataset review it is decided how the columns and codelists in source data should be transformed, so they can be mapped to the various cube components. 

Reviewing a dataset also helps to understand the context and coverage of the data, what the column definitions are and what (if any) codelists are in use.


## How is the data converted to RDF?

Source data is most commonly published in a tabular form (Excel or CSV) and so needs to be converted to the linked data form in order to be published in [GSS PMD](http://gss-data.org.uk/home). In practical terms, this conversion is done though the use of an open source tool called [table2qb](https://github.com/Swirrl/table2qb).

In brief, `table2qb` takes a few configuration files and the source data file in a ["tidy"](http://vita.had.co.nz/papers/tidy-data.pdf) form as inputs and produces RDF in Turtle format as output.
The [README](https://github.com/Swirrl/table2qb/blob/master/README.md) gives a detailed overview of how the tool works, whilst the "Usage" section [here](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md) has thorough explanations of each step.


Overall, when reviewing a dataset we need to think about what shape source data needs to be transformed to, so that it can be supplied as "tidy" input to `table2qb` and subsequently converted to RDF.


## Dataset review - high level steps

1. For each new dataset, review the metadata, methodology notes and any general notes, if available. This will ensure you have a good understanding of how the dataset was created, its coverage, scope and limitations.


2. Review any codelists used in the dataset. Some datasets reuse existing classification schemes (which might be mentioned in methodology/accompanying notes), some create their own, and some reuse existing ones whilst extending them to include custom codes. It's important to establish which of the above is the case, as it will aid in codelist definition later on.


3. Review the column headings and the type of values they hold, and decide how they will be mapped to [dimensions, measures and attributes](https://www.w3.org/TR/vocab-data-cube/#cubes-model) of a data cube. 
Broadly speaking, most columns can be mapped to dimensions; units of measurement and any optional attributes - to attributes; phenomenon being observed- to measures. The example [here](https://www.w3.org/TR/vocab-data-cube/#example) offers a good explanation of these concepts.


4. Whilst deciding on dimensions, attributes and measures for a given dataset, it's important to note that if the dataset is not already in a ["tidy" data](http://vita.had.co.nz/papers/tidy-data.pdf) form, then it will need to be transformed to tidy shape so it can be used as input to `table2qb`. This means that not all of the original dataset structure will be preserved, as e.g. some columns might need be merged into one, new columns created etc.

    Data wrangling is generally done in Jupyter notebooks using Python (see one example [here](https://github.com/ONS-OpenData/WG-Social-housing-vacancies/blob/master/main.ipynb)) and is not part of the review process. Ideally, the review process should take place first, so as to establish the shape of tidy data that the transformation step should aim for.


------------------------

**Example**

Looking at the example below (from https://www.w3.org/TR/vocab-data-cube/#example) we can plan the transformation needed to convert the data sample to tidy format, ready for `table2qb` processing:

<table id="example-data" style="text-align: left; width: 80%;">
  <tbody>
    <tr>
      <td style="vertical-align: top;"><br>
      </td>
      <td colspan="2" rowspan="1" style="vertical-align: top; text-align: center; font-weight: bold;">2004-2006<br>
      </td>
      <td colspan="2" rowspan="1" style="vertical-align: top; text-align: center; font-weight: bold;">2005-2007<br>
      </td>
      <td colspan="2" rowspan="1" style="vertical-align: top; text-align: center; font-weight: bold;">2006-2008<br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Male<br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Female<br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Male<br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Female<br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Male<br>
      </td>
      <td style="vertical-align: top; text-align: center; font-weight: bold;">Female<br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top; text-align: right; font-weight: bold;">Newport<br>
      </td>
      <td style="vertical-align: top;">76.7<br>
      </td>
      <td style="vertical-align: top;">80.7<br>
      </td>
      <td style="vertical-align: top;">77.1<br>
      </td>
      <td style="vertical-align: top;">80.9<br>
      </td>
      <td style="vertical-align: top;">77.0<br>
      </td>
      <td style="vertical-align: top;">81.5<br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top; text-align: right; font-weight: bold;">Cardiff<br>
      </td>
      <td style="vertical-align: top;">78.7<br>
      </td>
      <td style="vertical-align: top;">83.3<br>
      </td>
      <td style="vertical-align: top;">78.6<br>
      </td>
      <td style="vertical-align: top;">83.7<br>
      </td>
      <td style="vertical-align: top;">78.7<br>
      </td>
      <td style="vertical-align: top;">83.4<br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top; text-align: right; font-weight: bold;">Monmouthshire<br>
      </td>
      <td style="vertical-align: top;">76.6<br>
      </td>
      <td style="vertical-align: top;">81.3<br>
      </td>
      <td style="vertical-align: top;">76.5<br>
      </td>
      <td style="vertical-align: top;">81.5<br>
      </td>
      <td style="vertical-align: top;">76.6<br>
      </td>
      <td style="vertical-align: top;">81.7<br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top; text-align: right; font-weight: bold;">Merthyr
Tydfil<br>
      </td>
      <td style="vertical-align: top;">75.5<br>
      </td>
      <td style="vertical-align: top;">79.1<br>
      </td>
      <td style="vertical-align: top;">75.5<br>
      </td>
      <td style="vertical-align: top;">79.4<br>
      </td>
      <td style="vertical-align: top;">74.9<br>
      </td>
      <td style="vertical-align: top;">79.6<br>
      </td>
    </tr>
  </tbody>
</table>


The sample above contains 3 dimensions (time period, region and gender). Each observation represents the life expectancy for that population (the measure) and we will need an attribute to define the units (years) of the measured values.

This means that the source data sample should be converted to a shape with one row per observation (i.e. tidy data) where the new structure will contain the following columns: Time period, Region, Gender, Value, Measure Type, Unit. For more on Measure Type, which is needed for `table2qb`, see [here](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#measure-dimension-cubes). 

The snippet below shows the first few rows of what the transformed data should look like, so it can be used in `table2qb` processing:


| Time Period | Region | Gender | Value | Measure Type | Unit |
| ------  | ------ | ---- | ------ | ---- | ------ |
| 2004-2006 | Newport | Male | 76.7 | Life expectancy | Years |
| 2004-2006 |  Newport | Female | 80.7 | Life expectancy | Years |

-------------------------


5. Another thing to check whilst deciding on dimensions, measures and attributes for a data cube, is the existing components (if any) defined in `table2qb` configuration files: `columns.csv` and `components.csv`, which are stored in the dataset family repo (e.g. [ref_housing](https://github.com/ONS-OpenData/ref_housing))

* `components.csv` is a configuration file for `table2qb` that defines the components to be created.
* `columns.csv` is a file that describes the meaning of each column in the data and how to process the cells within it. 
* The following two sections describe how to create [columns.csv](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-cubes) and [components.csv](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-components). 
* Another example [here](https://github.com/Swirrl/table2qb/tree/master/resources/examples/employment) outlines how the various `table2qb` components come together during the running of the pipelines. 
* Where possible, existing components from the dataset family should be reused across datasets, so as to avoid creating new components for each one. However where necessary, new components should be created for dimensions/measures/attributes that have previously not been used.


6. If the dataset being reviewed is the first one in a given family, then both `components.csv` and `columns.csv` should be created with all the relevant components added.


7. Once the dimensions, measures and attributes have been chosen, we should consider codelists. After step 2 above, we should have an idea as to what types of codelists are used in the data. 
* If existing classification schemes are used, we can simply reuse them in `table2qb` transformations. For example, the Geography dimension mentioned [here](https://github.com/ONS-OpenData/ref_housing/blob/master/columns.csv) makes use of the existing definitions of statistical geographies from [statistics.data.gov.uk](http://statistics.data.gov.uk/). 
* For codelists that are created from scratch, a separate CSV file per [codelist](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-codelists) should be created, and should contain all possible values and any hierarchical structure.
* For codelists that reuse an existing classification scheme and extend it to include custom codes, the current approach is to create an entirely new codelist containing both existing and custom codes.

8. During the preparation of the configuration files for `table2qb`, it's worth making sure that all the guidelines listed [here](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#things-to-check) have been followed in order to avoid errors.


## Where to store review comments?

The current process of sharing and storing dataset review comments is as follows:

### Trello 

* One Trello card per dataset is usually created on the [GSS Datasets board](https://trello.com/b/47X9oZjK/gss-datasets). 
* During the review process, the card is moved to the "To Review" lane, and the comments on the output dimensions, codelists used etc. should be added directly to the card (e.g. https://trello.com/c/bIsgo4U8/121-dwelling-stock-estimates). These comments will be used as defining the target shape of tidy data in the subsequent data wrangling step.
* The card can then be moved to the "To Tidy" lane, where the dataset will be transformed according to the review comments.


### Git repo

* Usually, a single Git repo is created per dataset family/theme. For example, here's the repo used for Housing data: https://github.com/ONS-OpenData/ref_housing
* Once created, `columns.csv` and `components.csv` should be uploaded directly to the repo. These configurations files can then be updated with new components when new datasets are being reviewed.
* Any newly created codelists and their metadata should be saved in the `codelists` folder (e.g. https://github.com/ONS-OpenData/ref_housing/tree/master/codelists) and `codelists-metadata.json` (e.g. https://github.com/ONS-OpenData/ref_housing/blob/master/codelists-metadata.json) respectively. 



## What happens after the dataset is published?

Once the dataset has been reviewed, transformed, converted to linked data and published in [GSS PMD](http://gss-data.org.uk/home), another round of checks should take place. At this point, the checks should focus on making sure that the published data is displayed correctly on the page and no errors are present.
Some common things to check include:

* Check that the dataset page does not return Error 500.
This error can often be caused by having one Measure Type but multiple Units - e.g. a dataset having one Measure Type of `Count` but multiple Units of `Employees` and `Businesses` (see the full explanation here: https://trello.com/c/3pjBVbMD/3-uk-trade-in-goods-by-business-characteristics-experimental-statistics#comment-5c3f53176ecd7062ecb75dce). If that's the cause, a possible fix could be to create 2 separate Measure Types for e.g. `Count of employees` and `Count of businesses` instead.
* The output of Jenkins tests (e.g. https://ci.floop.org.uk/job/GSS_data/job/Housing/job/WG-Social-housing-vacancies/3/testReport/(root)/) - this will show if any tests run on the data have failed, and if so, what the cause was.
* Check that all Filters on the dataset page (e.g. http://gss-data.org.uk/dataset?uri=http%3A%2F%2Fgss-data.org.uk%2Fdata%2Fgss_data%2Fhousing%2Fwg-social-housing-vacancies) are displayed as expected, i.e. no multiple labels per filter option etc. 
* Select a few filters at random and make sure that the results produced match the selected criteria.
* Click on a couple of observation values to make sure the observation page that loads displays the correct value and the "Linked Data" section towards the bottom of the page has labels for all URIs.

If any errors are discovered in the data, they should be noted in the dataset Trello card and then fixed by either reprocessing the source data, updating components' configuration for `table2qb`, or both.