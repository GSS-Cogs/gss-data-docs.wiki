= Collected data transformation patterns =

== Drop non-numeric values ==

```
import numpy as np
table.drop(table.index[~tidy['Value'].map(np.isreal)], inplace=True)
```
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

