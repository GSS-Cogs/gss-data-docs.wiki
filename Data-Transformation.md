
The Data transformation stage revolves around cleaning messy data to generate a tidy data file that forms a well structured datacube.

The technology to use will vary depending on the data source, but for the majority of transformations we'll be using either the [databaker]() or [pandas]() python libraries.

In all cases, the transformation scripts are written in python within heavily annotated [jupyter notebooks]().

Given the ready availablity of tutorials on [pandas]() we will concentrate most of the documentation on on the newer [databaker]() library.

This section will close with a list of recommended real-life examples for both.


### Starting a price of work


1. Create a github repository for the data set, the repository name should be started with department name followed by data set name.

2. Clone repository in your local machine.

3. Start your tidy data code in new Jupyter book from cloned folder, save all related documents in data folder for future commit

5. Always use title of jupyter file as `main.py or main.ipynb` and final tidy data file name as `observations.csv`.
