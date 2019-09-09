
The following technologies in use by this project.

## Jenkins

Is an open source automation server, typically used for building continuous integration and continuous delivery
pipelines. In practical terms its a thing that can run a thing (anything you could run on the command line) and it can
either run that thing on demand, when triggered by another event, or on a timer.

For the purposes of this project Jenkins manages and runs the [Pipelines](Pipelines) we are creating, more specific information on how can be found under [Pipelines with jenkins](Pipelines-with-jenkins).

## table2qb

Table2qb (pronounced 'table to cube') is designed for representation of statistical data as Linked Data, using the RDF Data Cube Vocabulary. It is aimed at users who understand statistical data and are comfortable with common data processing tools, but it does not require programming skills or detailed knowledge of RDF.

The input to table2qb takes the form of a CSV file in the 'tidy data' structure. The interpretation of the columns in the input data is defined by the configuration file and follows set conventions, described in more detail below.

Further details can be found on the [table2qb github repo](https://github.com/Swirrl/table2qb)

An example [here](https://github.com/Swirrl/table2qb/tree/master/resources/examples/employment) outlines how the various `table2qb` components come together during the running of the pipelines.
