# Pipeline Step 1 - Read

The first step of our 'common' pipeline, called 'read', but is actually a bit broader. It covers how to go from a "file" or a reference to a "file" to a stream of data.

Exactly what this stream contains depends largely on the type of file and the type of data, but basically it covers two clear types of data:

1. Tabular Data - these are row and column based formats, such as CSV, TSV, Excel, etc.
2. Hierarchical Data - these are formats that have a hierarchical structure, such as XML, JSON, etc.

In addition, some formats can have multiple datasources in a single file. For example, an Excel file can have multiple sheets, and even a  single sheet can have multiple tables. In these cases, the data is split into multiple streams objects.

**DECISIONS**

* What do we support for Excel - multiple sheets definitely - what about tables. They are very useful, but not something we widely see. Tables are nested within a sheet - what do we do in these cases as we don't want to duplicate the data. 

* We quite commonly find, both in CSV and Excel, that there are multiple headers in a file, or even some pre-amble text. Ideally people would mark-up the data using an Excel table in these circumstances, but as Excel forces you (sensibly) to only have one header row for a table, this is often not the way it's done. We can with a reasonable amount of success detect this - often the header is the  first "full" line in the file (first line with the same length as the max length seen in the table). We should also allow people to specify a `skip-lines` value in the configuration for running the pipeline where this is known apriori.

* When do we expand a record into sub-events? It seems to be part of this step, but there are some complexities such as `skip-lines`

* How is runtime configuration merged with schema configuration? For example, `skip-lines` would rarely be part of the actual schema (although in some cases it may always be present) but we know that for the current run we want to skip 2 lines. (There are lots of examples like this). How do we merge these multiple configurations?

* Do we support other container formats, such as a folder reference, a ZIP file, etc.?

## Developer Experience

There seems to be to clear use-cases that we have encountered so far. In both of the examples here I'm going to say file, so worth reading the section on [What is a File](What_is_a_File.md) first.

### 1. I have a file, I want to know what's in it

This is basically only the first part which deals with identification. When we open a file, there may be some metadata with it, such as filename or content type. These can be used as hints as to how we should open and process the file. We can additionally try to find the content type through the [file magic][magic]. File extension is not a reliable way to determine the content type, but can be used as a hint. Often just trying several method in sequence is the best way to go, although also probably the slowest. 

Many of these would require the file to be re-opened, which seems a barrier to accept anything that can only be read once, such as an HTTP stream. 

**ISSUE**: Can we allow streams? If so, how do we handle the fact that we may need to read the file multiple times? Buffer in memory can be problematic for large files, but caching to disk could be an data protection issue.

Having discovered the file-type, we will need to open it to discover the contents. The contents will depend on the format, but will include:

* a single table
* a single hierarchical structure
* multiple tables (e.g. worksheets or tables in Excel)
* other 'files' such as from a folder or zip file

Thus this command is likely to discover multiple, and in some cases duplicate, sources of data.

So the output of this step returns a set of DataLocators, either TableLocator or HierarchicalLocator. 

These are basically a reference to a file, and a reference to the data within that file. The data is not read at this point, but the locator should be enough to read the data, including the format of the container.

** Questions**

 * What is the difference? Do we need two?
 * Should we be able to easily extend? Other possible sources could be a SQL query, a Sharepoint list, the EXIF data from an image, etc. 

The reason we have this step is that in many cases this is already enough to filter out the data we don't want. For example, if we are only interested in CSV files, we can filter out all the other files. If we are only interested in a particular worksheet in an Excel file, we can filter out the others.

Something like this:

``` python

def pipeline_read(file: str | ?, metadata: Mapping<str, str>, configuration?) -> Iterable<DataLocator>:
    pass

```

So, a couple of examples:

``` python
# Read a CSV file from local filesystem

stream = pipeline_read("data.csv")

```

or from an S3 bucket:

``` python
# Read a CSV file from S3

stream = pipeline_read("s3://bucket/data.csv")

```

we can also pass a file-like object:

``` python
# Read a file from a service client

with client.open("data.csv") as f:
    stream = pipeline_read(f)

```

## Locators

The output of this step is a set of locators. These are basically a reference to a file, and a reference to the data within that file. The data is not read at this point, but the locator should be enough to read the data, including the format of the container.

Now there are probably two use-cases for the output of this step:

1. Pass directly to the next step of a pipeline (e.g. `pipeline_read` -> `pipeline_identify`)
1. Serialize to form input of a separate pipeline

Why are there two separate models? The first case allows us to chain a pipeline together, and is the most common use-case. The second case allows us to serialize the pipeline and run it in a different environment. For example, we may want to run the step through a different process or distribute it to multiple machines to parallelise it.

We may also want to control the inputs to the identify step, so there is a possibility to run a single locator through multiple pipelines with different configuration. 

**Question** 

* If we serialize a locator built upon a file-like object, how do we serialize this? It would involve dumping the stream to a file. 
  * Do we get enough benefit out of this complexity? 

So, what would we expect to see? Trying to visualise these - the locators here are 
dumped so we can see the content - if accessed directly they would have a reference to the file.

``` python
# Read a CSV file from local filesystem
stream = pipeline_read("data.csv")

[
    {
        "type": "TableLocator",
        "source": {
            "type": "file",
            "filename": "/full/path/to/file/data.csv",
        }
        "url": "file:///full/path/to/file/data.csv",
        "content_type": "text/csv",
    }
]
```

or from Excel:

``` python
# Read a CSV file from local filesystem
stream = pipeline_read("data.xlsx")

[
    {
        "type": "TableLocator",
        "source": {
            "type": "excel",
            "subtype": "worksheet",
            "filename": "/full/path/to/file/data.xlsx",
            "sheet_name": "Sheet1",
        }
        "url": "file:///full/path/to/file/data.xlsx#Sheet1",
        "content_type": "teapplication/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    },
    {
        "type": "TableLocator",
        "source": {
            "type": "excel",
            "subtype": "table",
            "filename": "/full/path/to/file/data.xlsx",
            "table_name": "Table1",
        }
        "url": "file:///full/path/to/file/data.xlsx#Table1",
        "content_type": "teapplication/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    },
]
```

(In this case I think the URL format works as I believe tables and sheets cannot have the same name - but this is one to check)

Why do we need the URL - it's clearly a useful feature to be able to directly reference a sub-component of a file if known a-priori. We do not need both the source and url in theory, but though it would be useful to expand here as a complete example and we can consider pros and cons.


And here's a crazy use-case that I have no idea if we'd ever want to support, but it's an interesting one to think about:

``` python
stream = pipeline_read("data.xml", configuration={"xpath": "/Message/Children/Child"})

[
    {
        "type": "HierarchicalLocator",
        "source": {
            "type": "xml",
            "subtype": "xpath",
            "filename": "/full/path/to/file/data.xml",
            "xpath": "/Message/Children/Child[0]",
        }
        "url": "file:///full/path/to/file/data.xml#/Message/Children/Child[0]",
        "content_type": "text/xml",
    },
    {
        "type": "HierarchicalLocator",
        "source": {
            "type": "xml",
            "subtype": "xpath",
            "filename": "/full/path/to/file/data.xml",
            "xpath": "/Message/Children/Child[1]",
        }
        "url": "file:///full/path/to/file/data.xml#/Message/Children/Child[1]",
        "content_type": "text/xml",
    },
    ...
]
```


The examples above are just illustrative rather than a specification. 


[magic]: https://pypi.org/project/filemagic/