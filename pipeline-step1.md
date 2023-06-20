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

