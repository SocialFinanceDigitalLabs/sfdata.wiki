# SFData

The overarching purpose of this set of tools is to provide a framework for a lot of the common tasks we do and provide a set of easy-to-use tools that both our analysts and others who regularly work with data can use.

## The Problem

We often receive data - commonly in spreadsheets, but also in other formats - of varying quality. This data is often not in a format that is easy to work with, and often requires a lot of manual work to get into a format that is useful. These manual interventions are time consuming but can also lead to data errors. 

We perform these operations in a variety of settings. From standard analyst laptops to servers in the cloud, and even running in Pyodide in the browser. We'll list a few common anticipated use-cases below. 

The tasks are often repeated every time we get a new cut of the data. Sometimes it's in exactly the same format, but often it's not. Quickly being able to normalise it to a standard form so we don't need to update the analysis is important.

We often also work on standard datasets - but when I say standard, the interpretation of that standard varies quite significantly from organisation to organisation. 

## Common Use Cases

### I'm an analyst and I receive a monthly update from a project partner

The data is in a spreadsheet which is manually updated by the project partner. This means that every month the columns are ordered differently and the column names are slightly different. I need to be able to quickly get this data into a format that I can use for my analysis. In addition date formats vary, numbers are often represented as text, ocassionally there are formula errors included. I need to get back to the client with a list of issues with the data so they can fix it.

### I'm a data engineer and I'm writing a new tool based on a spreadsheet upload

Although we provide a template for people to fill in, they often don't use it. I need to be able to quickly identify the columns in the spreadsheet and map them to the columns in the database. I also need to be able to identify the data types and validate the data. I need to be able to do this in a way that is easy to maintain and update as the data changes. In addition people upload CSVs and Excel files, and I need to be able to handle both. 

### I'm a data scientist and I want to do some quick visualisations on a standard dataset

The dataset consists of about 8 different tables, including one file in XML, and I want to point the tool at a folder and get a set of named dataframes back that I can use for analysis. 

### I'm an engineer and I'm writing a data pipeline

As part of the pipeline I'm expecting to find a set of files in an upload folder. I need to determine the type of the file as well as a few other parameters such as date, and obviously the client it belongs to. I then need to standardise and run some simple validation checks on the data. I need to produce a set of data quality reports that I can feed back to the client. This needs to run unattended. 

### I'm an analyst and I have received a new file

I'm not sure what's in it - but I've opened it up and it looks ok, if a bit messy. There some descriptive text before the data starts, and the column names are in the second row. I need to be able to quickly identify the columns and get the data into a format that I can use for my analysis. I could do this manually, but I would also like it to be repeatable so that I can store the original file as well as the cleaned file for anyone who needs to repeat the analysis. I'd also like some basic data quality reports that I can send back to the client, such as the number of empty fields, the variabiliity in each column etc. (there are several off the shelf tools that does this - but I want to make it simple to run those)

### I'm an analyst and I've been given an XML/JSON file and I have no idea what this is

Is it possible for me to learn how to configure a tool to convert this into a set of tables? I don't want to have to learn how to write XSLT or JSONPath.


## What sort of issues do we commonly see?

Here are some of the issues we commonly see:

* Column names are not consistent (capitalisation, spelling, spaces etc)
* Column names are not in the first row
* Column names have prefixes or suffixes (e.g. `2019-01-01 - Sales`)
* Duplicate columns
* Missing columns
* Extra columns
* Columns from multiple tables in the same sheet (wide format)
* Columns belonging to the same table in different sheets (long format)
* Dates stored as text - in a variety of formats (even varying within the same file and between columns)
* Numbers stored as text
* Integers stored as floats
* Formula errors
* Empty rows
* Categorical values with misspellings, capitalisation errors, values not in the set etc. 
* List data within a columnn (CSV within CSV)
* Strangely structured XML - inconsistent bag containers etc. 
* Misunderstanding of namespaces in XML
* Non-adherence to XML Schema


## The Stages of the Common Framework
The common approach we'll use can be broken into the following steps:
1. [Ingest](./Step-1-Ingest)
1. [Identification](./Step-2-Identify)
1. [Data Type Conversion](./Step-3-Convert)
1. [Record Normalisation](./Step-4-Normalise)
1. Validation

## Other Key Concepts

1. [Schema](./What-is-a-Schema)
1. [Profile](./What-is-a-Profile)
1. [Metadata](./What-is-the-Metadata)