
The following is a (non exhaustive) list of things to consider during a dataset review.

**Note** - these high level steps will be expanded on in the [Table2qb & RDF Considerations](Table2qb-&-RDF-Considerations) section, following the [example review](example-review).

1. For each new dataset, review the metadata, methodology notes and any general notes, if available. This will ensure you have a good understanding of how the dataset was created, its coverage, scope and limitations.


2. Review any codelists used in the dataset. Some datasets reuse existing classification schemes (which might be mentioned in methodology/accompanying notes), some create their own, and some reuse existing ones whilst extending them to include custom codes. It's important to establish which of the above is the case, as it will aid in codelist definition later on.

3. Review the column headings and the type of values they hold, and decide how they will be mapped to dimensions, measures and attributes of a data cube (see below for further reading on these).

4. Whilst deciding on dimensions, attributes and measures for a given dataset, it's important to note that if the dataset is not already in a "tidy" data form, then it will need to be transformed to tidy shape so it can be used as input to [table2qb](Technologies). This means that not all of the original dataset structure will be preserved, as e.g. some columns might need be merged into one, new columns created etc.

Further reading:
* https://www.w3.org/TR/vocab-data-cube/#cubes-model
* https://www.w3.org/TR/vocab-data-cube/#example
* http://vita.had.co.nz/papers/tidy-data.pdf
