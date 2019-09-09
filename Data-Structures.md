
This section is a high level description of the data structures we’ll be referring to throughout.

## Dataset

A Dataset is a collection of data, for our purposes these are typically in a tabular structure and come in a variety of formats, with MS Excel and CSV being by far the most common. If you’ve used spreadsheet software before then the chances are you’ve used some variation of a dataset.

Further reading:
[RDF data cube](https://www.w3.org/TR/vocab-data-cube/)

## DataCube

A DataCube is a dataset where the data has been flattened is such a way that it can be represented as “cube” of data.

For example, the following data:

![tidy data](https://github.com/ONS-OpenData/gss-data-docs/blob/master/resources/smallExampleTidyDataSlice.png)

Informs the 2010 section of the following cube.

![OLAP cube](https://github.com/ONS-OpenData/gss-data-docs/blob/master/resources/OLAPcube.png)

If you compare the data shown in the images you can see exactly how the non-observation columns becomes the sides of the cube. It’s this use of the non-observations columns from the tidy data file that results in them being called “dimensions”.

The intention behind this is to make the data easy to query, so a user interested in (for example) the number of red bikes sold in 2010 can get straight to that datapoint and have all relevant information to hand without needing to reference the larger dataset.

In other words, if you can easily slice to this:

![one data row](https://github.com/ONS-OpenData/gss-data-docs/blob/master/resources/onsObservationRow.png)

And have everything you need without needing to download (or even be aware of) the larger dataset this observation was sourced from.

This structuring is commonly referred to as "Tidy" data, which is structured and machine-readable data where each observation is row, each variable a column and each type of observational unit forms a table.

Further reading:
* https://en.wikipedia.org/wiki/OLAP_cube
* http://www.hypertextbookshop.com/dataminingbook/public_version/contents/chapters/chapter003/section004/blue/page004.html


## RDF (Resource Description Framework) Datacube

RDF can be used as a method for conceptual description or modeling of information that is implemented in web resources using a variety of syntax notations and data serialization formats.

Less obtusely, it’s an effective way of describing concepts and the relationships between them, which allows our users to perform advanced data analytics (such as searching data related to a concept across all available datasets).


To tie this in to the section on Datacubes:

- Each dimension of a dataset is made up of concepts
- These concepts are defined by a concept or code list.
- These lists are then married to appropriate semantic web vocabularies.
- The (now fully semantically described) datacube can now be written to the RDF Data cube format.

For a more technical description of RDF data cubes please see [dimensions, attributes and measures](https://www.w3.org/TR/vocab-data-cube/#dsd-dimensions),

Further Reading:
* https://www.w3.org/TR/vocab-data-cube/
* https://en.wikipedia.org/wiki/Resource_Description_Framework
* https://www.w3.org/standards/semanticweb/ontology
