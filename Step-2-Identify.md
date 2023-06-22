# Pipeline Step 2 - Identify

Having located the data, it is now time to identify what it is. Identification is a process of determining the type and the structure of the data. In practice, this involves trying to match the data to a known schema.

There are several different approaches that can be taken, and it does depend on the use-case. Here are some of the ones we have seen:

* Filename Match - sometimes filenames follow a standard pattern, and using a regular expression or glob pattern one can match the filename to a known record type. Regular expressions can also be used to extract additional metadata from a filename/filepath such as the organisation, date, etc.

* URL Match - from [Step 1](./Step-1-Ingest) we have a URL for each data source. In addition to the filename, the URL may contain additional metadata that can be used to match to a known record type, such as the full file-path and the hash fragment including the name of a worksheet or a table. 

* Header Match - in tabular files, the header row can be used to match to a known record type. The biggest problem with this approach is when headers are inconsistently used. We often find additional spaces and other characters in headers meaning we don't have a direct match. This match type needs to be able to handle some fuzziness.

* Root Element Match - in XML files, the element names (including or excluding namespace) can be used to match to a known record type. 

* Hierarchical Key Match - if the data is hierarchical, then the keys can be used to match to a known record type. This is conceptually similar to the Header match.

Additionally there is no guarantee at this stage that a row represents a single record, that columns aren't duplicated, or that we know what all the columns are supposed to represent. 

**CONFUSION**

A complicating factor here is that particularly in tabular formats, blank lines or other content may preceed the table. This means that the first row may not be the header row. In this case, we need to be able to skip rows until we find the header row. This is arguably a locator issue - but the 'expected' headers are very helpful if scanning a table to see where it may start - which would help locate but also identify the table within Step 1 - 🐓 or 🥚 ?


## Return Type

``` python

def pipeline_identify(stream: Iterable<DataLocator>, schema: Schema, configuration?) -> Iterable<StreamEvent>:
    pass
```


This step now returns a series of events describing the data. It may be tempting to expand the data all the way down to each cell for a tabular format, but to be honest we have found that this can lead to poor performance. This may be down to the implementation in question though, so this should be investigated and ways of optimising should be considered. 

The examples below are again just illustrative rather than a specification. All the examples assume that the schema have unique field ids. This may be achieved by including a table namespace - I just haven't done that for these examples. In the actual implementation the field references are likely to be references to objects rather than just identifiers.

## Examples

```python
stream = [
    DataLocator(url="file://data/2020-01-01.csv"),
]
stream = pipeline_identify(stream, schema)

[
    StartTableEvent(url="file://data/2020-01-01.csv", offset=3),
    StartHeaderEvent(),
    CellEvent(value="Letter Column", column_index=0, field_id='letter_column'),
    CellEvent(value="Number Column", column_index=1, field_id='number_column'),
    CellEvent(value="Date Column", column_index=2, field_id='date_column'),
    EndHeaderEvent(),
    StartRowEvent(row_index=0),
    CellEvent(value="A", column_index=0, field_id='letter_column'),
    CellEvent(value="1", column_index=1, field_id='number_column'),
    CellEvent(value="2020-01-01", column_index=2, field_id='date_column'),
    EndRowEvent(row_index=0),
    StartRowEvent(row_index=1),
    CellEvent(value="B", column_index=0, field_id='letter_column'),
    CellEvent(value="2", column_index=1, field_id='number_column'),
    CellEvent(value="2021-01-01", column_index=2, field_id='date_column'),
    EndRowEvent(row_index=1),
    EndTableEvent(url="file://data/2020-01-01.csv", offset=3),
]

```

Here's an example where we have both a duplicate and an unknown column:

```python


stream = pipeline_identify(stream, schema)

[
    StartTableEvent(url="file://data/2020-01-01.csv", offset=3),
    StartHeaderEvent(),
    CellEvent(value="Letter Column", column_index=0, field_id='letter_column'),
    CellEvent(value="Number Column", column_index=1, field_id='number_column'),
    CellEvent(value="Date Column", column_index=2, field_id='date_column'),
    CellEvent(value="Number Column", column_index=3, field_id='number_column'),
    CellEvent(value="Unkown Column", column_index=4),
    EndHeaderEvent(),
    StartRowEvent(row_index=0),
    CellEvent(value="A", column_index=0, field_id='letter_column'),
    CellEvent(value="1", column_index=1, field_id='number_column'),
    CellEvent(value="2020-01-01", column_index=2, field_id='date_column'),
    CellEvent(value="11", column_index=3, field_id='number_column'),
    CellEvent(value="?", column_index=4),
    EndRowEvent(row_index=0),
    StartRowEvent(row_index=1),
    CellEvent(value="B", column_index=0, field_id='letter_column'),
    CellEvent(value="2", column_index=1, field_id='number_column'),
    CellEvent(value="2021-01-01", column_index=2, field_id='date_column'),
    CellEvent(value="22", column_index=3, field_id='number_column'),
    CellEvent(value="?", column_index=4),
    EndRowEvent(row_index=1),
    EndTableEvent(url="file://data/2020-01-01.csv", offset=3),
]

```

A hierarchical example might look like this:

```python
[
    StartTreeEvent(url="file://data/2020-01-01.json"),
    StartElementEvent(name="", "type": "object"),
    StartElementEvent(name="row", "type": "object"),
    StartElementEvent(name="letter", "type": "string"),
    CellEvent(value="A", field_id='letter_column'),
    EndElementEvent(name="letter", "type": "string"),
    StartElementEvent(name="number", "type": "integer"),
    CellEvent(value="1", field_id='number_column'),
    EndElementEvent(name="number", "type": "integer"),
    StartElementEvent(name="date", "type": "date"),
    CellEvent(value="2020-01-01", field_id='date_column'),
    EndElementEvent(name="date", "type": "date"),
    EndElementEvent(name="row", "type": "object"),
    StartElementEvent(name="row", "type": "object"),
    StartElementEvent(name="letter", "type": "string"),
    CellEvent(value="B", field_id='letter_column'),
    EndElementEvent(name="letter", "type": "string"),
    StartElementEvent(name="number", "type": "integer"),
    CellEvent(value="2", field_id='number_column'),
    EndElementEvent(name="number", "type": "integer"),
    StartElementEvent(name="date", "type": "date"),
    CellEvent(value="2021-01-01", field_id='date_column'),
    EndElementEvent(name="date", "type": "date"),
    EndElementEvent(name="row", "type": "object"),
    EndElementEvent(name="", "type": "object"),
    EndTreeEvent(url="file://data/2020-01-01.json"),
]
```

At this stage we have a representation of the data as it is in the file. 

## Advanced Functionality

The RTOF specification allows for multiple records to be included in the same sheet. RTOF have some one-to-many relationships
in the data, and for some users inputting data accross sheets is difficult, so we do allow for a "wide" format that includes
the relationship. Consider the following functionality:

```csv
id, name, address, home_phone, mobile_phone
1, John Smith, 1 High Street, 01234 567890, 07890 123456
```

There are two different tables here, person and phone:

Person:
  * id [primary key]
  * name
  * address

Phone:
  * person_id [primary key, foreign key to person.id]
  * phone_type [primary key]
  * phone_number

In RTOF we allow a very specific format for this where a "group" of columns belonging to a sub entity must have the standard field name with a shared suffix, re-writing the example above slightly, we get:

```csv
id, name, address, phone_type_1, phone_number_1, phone_type_2, phone_number_2
1, John Smith, 1 High Street, home, 01234 567890, mobile, 07890 123456
```

This is a very specific format, and it's not always easy to use, but it does allow for a single sheet to contain multiple records. There are probably more general forms of this that we could support, but we can consider this a stretch goal.

```python
[
    StartTableEvent(url="file://data/people.csv"),
    StartHeaderEvent(),
    CellEvent(value="id", column_index=0, field_id='id'),
    CellEvent(value="name", column_index=1, field_id='name'),
    CellEvent(value="address", column_index=2, field_id='address'),
    CellEvent(value="phone_type_1", column_index=3, field_id='phone_type', field_group="_1"),
    CellEvent(value="phone_number_1", column_index=4, field_id='phone_number', field_group="_1"),
    CellEvent(value="phone_type_2", column_index=5, field_id='phone_type', field_group="_2"),
    CellEvent(value="phone_number_2", column_index=6, field_id='phone_number', field_group="_2"),
    EndHeaderEvent(),
    StartRowEvent(row_index=0),
    CellEvent(value="1", column_index=0, field_id='id'),
    CellEvent(value="John Smith", column_index=1, field_id='name'),
    CellEvent(value="1 High Street", column_index=2, field_id='address'),
    CellEvent(value="home", column_index=3, field_id='phone_type', field_group="_1"),
    CellEvent(value="01234 567890", column_index=4, field_id='phone_number', field_group="_1"),
    CellEvent(value="mobile", column_index=5, field_id='phone_type', field_group="_2"),
    CellEvent(value="07890 123456", column_index=6, field_id='phone_number', field_group="_2"),
    EndRowEvent(row_index=0),
    EndTableEvent(url="file://data/people.csv"),
]

```

