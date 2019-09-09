The current process of sharing and storing dataset review comments is as follows:

### Trello

* One Trello card per dataset is usually created on the [GSS Datasets board](https://trello.com/b/47X9oZjK/gss-datasets).
* During the review process, the card is moved to the "To Review" lane, and the comments on the output dimensions, codelists used etc. should be added directly to the card (e.g. https://trello.com/c/bIsgo4U8/121-dwelling-stock-estimates). These comments will be used as defining the target shape of tidy data in the subsequent data wrangling step.
* The card can then be moved to the "To Tidy" lane, where the dataset will be transformed according to the review comments.


### Git repo

* Usually, a single Git repo is created per dataset family/theme. For example, here's the repo used for Housing data: https://github.com/ONS-OpenData/ref_housing
* Once created, `columns.csv` and `components.csv` should be uploaded directly to the repo. These configurations files can then be updated with new components when new datasets are being reviewed.
* Any newly created codelists and their metadata should be saved in the `codelists` folder (e.g. https://github.com/ONS-OpenData/ref_housing/tree/master/codelists) and `codelists-metadata.json` (e.g. https://github.com/ONS-OpenData/ref_housing/blob/master/codelists-metadata.json) respectively.
