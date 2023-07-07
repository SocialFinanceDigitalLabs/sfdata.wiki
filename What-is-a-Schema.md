# What is a Schema?

A schema is a description of the structure of a dataset. It is a set of rules that describe the structure of the data. It can be used to validate the data, and to convert the data into a standard format.

We currently have a draft [sfdata-schema](https://github.com/SocialFinanceDigitalLabs/sfdata-schema/) that converts a given `yml` or `json` schema to python code, using dataclasses. It doesn't yet support the current schema philosophy presented in the different examples in this documentation, but it can be used as inspiration. 

It should accept both a single file schema or multiple files. We also need to define the language that it accepts. We can also use [XML data types](https://www.w3.org/TR/xmlschema-2/#built-in-datatypes) for this.


