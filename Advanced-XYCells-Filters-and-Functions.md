
This page delves into some of the "under the hood" mechanisms you can use to power more complicated extraction methods.

# XYCells

We'll start by talking a bit about what you're manipulating when using databaker for cell selection and dimensioning.

Databaker is based around the concept of conditionally selecting cells from a table and is intended to follow the same logic you would apply making selections in a spreadsheet by hand. That's a deliberate api choice - if you imagine navigating around a spreadsheet, someone with passing familiarity with python should be able to follow the selection mechanics of a well written databaker script.

Under the hood however, a "table" in databaker contains two unordered lists of objects called XYCells (actually pointers to XYCells - we don't actually store it all twice) and a whole bunch of methods for filtering or expanding one of those lists.

Each of these XYCell objects is patterned as follows.

```python
class XYCell(object):
    self.value       # the literal value, what you see in the tabulated source
    self.x           # the absolute horizontal offset (zero indexed). so it x is 0 we're in column A
    self.y           # the absolute vertical offset (zero indexed). so it y is 0 we're in row 1
    self.properties:
       """
       A varying list of BOOLEAN cell properties that are extracted during the databaker load process (success and available properties will
       vary depending on source)

       'bold', 'size', 'italic', 'font_name', 'strikeout', 'underline', 'font_colour',
       'background_colour', 'any_border', 'all_border', 'richtext', 'blank', 'a_date', 'formatting_string'

       Can be accessed via eg: self.properties.blank
       """
    }

# NOTE - there are a number of properties beyond those in the example, they're intended as supplementary information to allow more advanced or performant conditional selection.
```

Please note, that earlier I said two lists of cells which consists of:
- A "pristine", read-only, all cells on the tab list.
- The "current selection" list of cells.

So...how does is work in practice?

Think of this example:
`observation = tab.excel_ref("A").expand(RIGHT).is_not_blank()`

Databaker is:
- `tab.excel_ref("A")` - from the 'tab' (a direct pointer to the pristine source) filter out all xyCells that don't have a .x value of 0 and put the result in the current selection list.
- `.expand(RIGHT)` looks for cells from the pristine selection with the same .y (vertical) property as a selected cell but with a greater x value (i.e "to the right" but on the same plane) and add them to the current selection.
- `.is_not_blank()` filters out all xyCells from the current selection that have a IsBlank:True property.

So the vast majority of databaker selection methods boil down to two principles:

- Filter the "current selection" down based on their xyCell attributes and properties.
- Expand the "current selection" by bringing in cells from the "pristine" bag, based on xyCell attributes and properties


To demonstrate the power if this - here's a specious and overcomplicated example of direct XYCell filtering:

```python
# Select all cells from a table that end with a,b,c or d
# And otherwise only contain digits
# Except that it also start with the word "cheese"
# But don't select if the number 8 is used.
cells = [x for x in tab if str(x)[-1] in ["a", "b"."c", "d"] and "8" not in x and join("".spit(x[6:])).isdigit() and x.lower().startswith("cheese")]
```

To clarify, this is **not** how you would write production code (readability counts remember, a major purpose of the databaker api is to be easy to follow), but this **is** how you leverage xyCell attributes/properties to create the filters/functions/methods we then use in our scripts (and it's how `expand(), is_not_blank()` etc work under the hood).

It's also how you create reusable functions for recipes as well as powerful custom filters (more on this follows).


# Advanced Filters

A databaker filter (called with the .filter() method) uses the following rules.

- A filter must take a single xyCell as an argument
- A filter returns True or False depending on the attributes and properties of that xyCell.

Here are some simple examples:


Filter cells looking for CDID patterns using regular expressions (CDID codes are 4 character combinations of upper case letters and numbers) but ignoring whitespace.

```python
# Note - we compile the search pattern outside the function, this is more performant as we only have to compile it once.
pattern_cdid = re.compile("^[A-Z0-9]{4}$")
def is_cdid(xyCell):
    return True if pattern_cdid.match(str(xyCell.value).strip()) else False

# Usage
cdid_cells = tab.filter(is_cdid)
```

You can also use a constructor to create filters that have attributes of their own (so filters that can take an argument).

Example - filters to only include cells that contain the text value of "imports"
or "exports" of any casing and regardless of whitespace.

```python

class import_or_export(object):

  def __init__(self, wanted):
    self.wanted = wanted

  def __call__(self, xyCell):
    return True if xyCell.value.lower().strip() in wanted else False

# Usage
flow = tab.filter(import_or_export(["imports", "exports"]))

```

# Advanced Selections

You can also use an understanding of xyCells to create advanced selection functions.

For example, a recurring issue with spreadsheets is where the relationship between an observation and a dimension is **both** RIGHT and LEFT depending on context. You can use an understanding of xyCells to handle this.

Example data:

|  | A | B | C | D | E | F | G |
|--|---|---|---|---|---|---|---|
| 1  | | | 2000 | | | 2001 | |
| 2  | | 89 | 213 | 23 | 234 | 52 | 23 |
| 3  | | 234 | 21 | 2 | 5 | 3 | 34 |
| 4  | | 54 | 98 | 56 | 23| 34 | 243|
| 5  | | 891| 812 | 6 | 12 | 54| 34 |

An example function to extract this data

```python

def get_time_dimension(tab):

    # Create time dimension
    time_cells = tab.excel_ref("B1").expand(RIGHT)
    dim = HDim(time_cells, "Time", DIRECTLY, ABOVE)

    # Where blank: check left and right of each dimension header
    # to find the valid time value
    for cell in dim.hbagset:
        for offset in [-1, 1]:
            offset_cell = [x for x in time_cells if x.x+offset == cell.x]
            if len(offset_cell) == 1:
                if not offset_cell[0].properties["blank"]:
                    dim.AddCellValueOverride(cell, offset_cell[0].value)
                    break
    return dim

dimensions = [
    get_time_dimension(tab)
  ]

```

which gets you:

![dynamic overrides](https://github.com/GSS-Cogs/gss-data-docs/blob/master/resources/dynamic-overrides.jpeg)
