# Pipeline Step 2 - Identify

Having located the data, it is now time to identify what it is. Identification is a process of determining the type and the structure of the data. In practice, this involves trying to match the data to a known schema.

There are several different approaches that can be taken, and it does depend on the use-case. Here are some of the ones we have seen:

* Filename Match - sometimes filenames follow a standard pattern, and using a regular expression or glob pattern one can match the filename to a known record type. Regular expressions can also be used to extract additional metadata from a filename/filepath such as the organisation, date, etc.

* Worksheet Match - in Excel files, the worksheet name can be used to match to a known record type. This is often used when there are multiple worksheets in a file, and each worksheet represents a different record type.

* Header Match - in tabular files, the header row can be used to match to a known record type. The biggest problem with this approach is when headers are inconsistently used. We often find additional spaces and other characters in headers meaning we don't have a direct match. This match type needs to be able to handle some fuzziness.

* Root Element Match - in XML files, the element names (including or excluding namespace) can be used to match to a known record type. 

* Hierarchical Key Match - if the data is hierarchical, then the keys can be used to match to a known record type. This is conceptually similar to the Header match.

**CONFUSION**

A complicating factor here is that particularly in tabular formats, blank lines or other content may preceed the table. This means that the first row may not be the header row. In this case, we need to be able to skip rows until we find the header row. This is arguably a locator issue - but the 'expected' headers are very helpful if scanning a table to see where it may start - which would help locate but also identify the table within Step 1 - 🐓 or 🥚 ?

## Return Type

``` python

def pipeline_identify(stream: Iterable<DataLocator>, schema: Schema, configuration?) -> Iterable<StreamEvent>:
    pass
```


This step now returns a series of events describing the data. It may be tempting to expand the data all the way down to each cell for a tabular format, but to be honest we have found that this can lead to poor performance. This may be down to the implementation in question though, so this should be investigated and ways of optimising should be considered. 

## Examples

```python
stream = [
    DataLocator(url="file://data/2020-01-01.csv"),
]
stream = pipeline_identify(stream, schema)

[
    StartTableEvent(url="file://data/2020-01-01.csv", offset=3),
    StartHeaderEvent(),
    CellEvent(value="Letter", column_index=0),
    CellEvent(value="Number", column_index=1),
    CellEvent(value="Date", column_index=2),
    EndHeaderEvent(),
    StartRowEvent(row_index=0),
    CellEvent(value="A", column_index=0),
    CellEvent(value="1", column_index=1),
    CellEvent(value="2020-01-01", column_index=2),
    EndRowEvent(row_index=0),
    StartRowEvent(row_index=1),
    CellEvent(value="B", column_index=0),
    CellEvent(value="2", column_index=1),
    CellEvent(value="2021-01-01", column_index=2),
    EndRowEvent(row_index=1),
    EndTableEvent(url="file://data/2020-01-01.csv", offset=3),
]

```

The examples above are just illustrative rather than a specification. 
