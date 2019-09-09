Each statistical dimension has a set of possible values, typically a classification scheme of some form. Each of these values should have an identifier and a label. The set of possible values for a given dimension is held in a codelist.

To create a codelist, you need a CSV file that should have 4 columns with the following headings:

`Label`, `Notation`, `Parent Notation`, `Sort Priority`

The file should have one row for each code in the list. The values of the cells in each column should be as follows:

* `Label`: a text label for the code. This should indicate to a user of the data what the code refers to. It should ideally be relatively short and human-readable.
* `Notation`: this is the basis of the identifier for the code. The `Notation` is used to generate the URI for the code by appending it to a prefix, so the `Notation` must be unique within each codelist file: i.e. all rows in the file must have different notations. The value for `Notation` should be a string with no spaces and only containing characters that are allowed in URIs. If any punctuation is required, it's best to use to hyphens and underscores.
* `Parent Notation`: this column is optional and can be used to define hierarchical concept schemes. If present, the value in this column must correspond to the `Notation` of one of the other codes in the list.
* `Sort Priority`: this column is optional and indicates the way the codes should be ordered in a codelist. Typically, top level code (e.g. `All`, `Total` etc.) is coded with 1, and the rest of the codes with 2, 3 and so on.

If a codelist needs to be created based on the values used in source data, it's best to create the codelist directly as part of the data wrangling step and save it as a separate CSV file.

For codelists that are similar, there are several possible ways of managing that. One way is to create a single codelist and namespace the codes within it - e.g. the [age groups codelist](https://github.com/ONS-OpenData/ref_common/blob/master/codelists/age-groups.csv) combines a variety of age bands, all namespaced with separate prefixes - e.g. `agq/1-4`, `agr/15-24` etc to distinguish between the different classifications. Another option is to simply create separate codelists instead of using namespaces in `Notation`.
