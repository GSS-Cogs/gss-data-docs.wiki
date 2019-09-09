
The following are additional considerations based on the linked open data goal of this work. This is a continuation of
the [high level steps](high-level-steps) of a dataset review.

5. Another thing to check whilst deciding on dimensions, measures and attributes for a data cube, is the existing components (if any) defined in the configuration files: `columns.csv` and `components.csv`, stored in the dataset family repo (e.g. [ref_housing](https://github.com/ONS-OpenData/ref_housing))

* `components.csv` is a configuration file for `table2qb` that defines the components to be created. Here is an [example components.csv]().

* `columns.csv` is a file that describes the meaning of each column in the data and how to process the cells within it. Here is an [example columns.csv]().

* The following two sections describe how to create [columns.csv](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-cubes) and [components.csv](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-components).

* In all cases, existing components from the dataset family should be reused across datasets whenever possible.
Where the dataset being reviewed is the first one in a given family, then both `components.csv` and `columns.csv` should be created with all the relevant components added.


7. Once the dimensions, measures and attributes have been chosen, we should consider codelists. After step 2 above, we should have an idea as to what types of codelists are used in the data.
* If existing classification schemes are used, we can simply reuse them in `table2qb` transformations. For example, the Geography dimension mentioned [here](https://github.com/ONS-OpenData/ref_housing/blob/master/columns.csv) makes use of the existing definitions of statistical geographies from [statistics.data.gov.uk](http://statistics.data.gov.uk/).
* For codelists that are created from scratch, a separate CSV file per [codelist](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#creating-codelists) should be created, and should contain all possible values and any hierarchical structure.
* For codelists that reuse an existing classification scheme and extend it to include custom codes, the current approach is to create an entirely new codelist containing both existing and custom codes.

8. During the preparation of the configuration files for `table2qb`, it's worth making sure that all the guidelines listed [here](https://github.com/Swirrl/table2qb/blob/master/doc/usage.md#things-to-check) have been followed in order to avoid errors.
