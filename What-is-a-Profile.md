# What is a Profile?

A profile, together with the [Schema](./What-is-a-Schema) defined the parameters for a pipeline. 

The profile references one or more schemas that should be used for processing the data, and configures the pipeline with which features should be activated and any additional parameters that are required.

For example, a schema may define a set of standard fields. However, for a particular dataset, the column headings are very different
from the standard. The profile can be used to map the columns in the dataset to the standard fields in the schema.

The profile also defines the type of data that is being processed. For example, is it a single file, or a set of files in a folder? Is it a CSV file or an Excel file? Is it XML or JSON? Or should these be auto-detected and matched to the appropriate schema?

Other options can include mappings for categorical values and whether a pipeline run should be permissive (include unknown values) or restrictive (remove or fail if unknown values are found).

