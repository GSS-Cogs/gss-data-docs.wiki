This wiki page provides a high level overview of a dataset review process.

## What's involved in a dataset review?

A dataset involves examining a [dataset](Data-Structures) as a team.

These examination includes but is not limited to a study of its columns, observation values and metadata, and establishes how the data could be transformed in order to be eventually converted to an [RDF data cube](Data-Structures).

This will typically be undertaken as a team exercise, with the goal being to highlight challenges and potential blockers.

At this stage we're focussed more on **what** we need to do do more than **how** we're going to do it.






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
