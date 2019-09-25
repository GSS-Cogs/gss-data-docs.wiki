
### Standards and Style

Python written for the COGS project is aiming to be compliant with the [pep8 Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/).

This is accomplished via a jupyter lab plugin for code formatting (you won't need to remember the
entire standard). Install instructions for this plugin are included as part of the [software installation guide](Software-Installation-Guide).


Beyond that, the guiding principle to consider when creating notebooks is as follows:

*Pipelines work on data that's often created by people, people are inconsistent data producers so all
pipelines will eventually break - so the goal of all extraction code is to be easily understood, maintained and updated.*

To help realise that the following is a list of conventions and rules for writing transformation code (examples will follow that highlight the structure of a transformation piece with these conventions applied):

* Run your scraper in a notebook cell of its own to get immediate output of the result.

* When you get the chosen distribution(s) from the scraper, do so in its own notebook cell. Create some visible output of what you've selected.

* Create a cell that represents the bulk of the processing, a principle processing cell. This cell should either process a single "tab" of data, or (preferably) loop through and process multiple tabs.

* If you need to filter the selection of tabs do so with a [python list comprehension](https://www.programiz.com/python-programming/list-comprehension) placed just before the "for tab in tabs:" loop.

* Each selection (observations, time, geography etc) should be handled where possible in its own block of code. Where a single selection requires more than four lines, use comment demarcation (i.e "`#--- Select obervations ---`") to make it clear where multiple smaller code blocks are informing a single selection of cells.

* Each block of selection code should start with a comment plainly stating the *intent* of the code (this is very useful for debugging broken pipelines). Stating what seems obvious is fine, it may not be as obvious a year later!

* Where possible every selection block should end with an assertion or sanity check, to help confirm the
desired values have been selected. One (maybe 2) lines is enough, more than that and it's better to skip the assertion to avoid the complexity.

* The selection for dimensions should happen before and separately from dimension creation.

* Every conversion segment (which usually equates to one extracted tab of data) should result in at least one html preview via savepreviewhtml. This preview code must **always be included** (they are integral to debugging broken pipelines).

* The correct convention for a flattened sheet of data is `tidy_sheet`.

* The correct convention for a list of `tidy_sheet`'s is `tidied_sheets`.

* Wherever possbile, name variables and functions using `snake_case` rather than `CamelCase`, i.e use `my_variable = 1` not `MyVariable = 1`.

* Any post processing operation that cannot fit onto a single overlapping line (so about a line and a half) should be done via a function using the pandas `.apply()` mechanism. This function should be plainly commented to explain what it's for (again, the *intent* is the important part here).

* Any complex pandas operation or lambda function should be commented. Again, the comment should detail *intent*.

* The concatenation and writing of the output should happen in an individual cell that is the last-but-one cell in the notebook.

* The last cell in the notebook should write the metadata.


### Further Reading And Resources

[Example 1](https://github.com/ONS-OpenData/ONS-LTIM-Passenger-Survey-4.04/tree/refactor).
