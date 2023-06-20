# What is a File

When we say file we typically refer to an openable object or a string reference to one, but more specifically, the files we encounter are often one of the following:

* A plain file on disk
* A file received from a HTTP request by Flask or Django
* A file received from JavaScript either directly into Pyodide or via PRPC
* An array of bytes in memory (or a memory view)
* A file on a remote system, such as Sharepoint or S3

We also sometimes encounter file collections:

* folders (recursive or not)
* ZIP files
* JSONL files

Some of these are more complex than others, and may require authentication details to access. Unless we specify otherwise, we assume that when we say file, it's any of the examples of above.