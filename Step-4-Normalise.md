# Pipeline Step 4 - Record Normalisation

Now that we have identified all the data and converted it to the correct type, we can now normalise the data. This means that we will be converting the data into a standard format that can be used by the pipeline.

This means creating records for each of the data points that we have identified. In some cases we may be missing data, in some cases we may have duplicates. We will need to deal with these issues as we go.

The first decision to make is how we want to key the data. Some datasets will have a primary key, some will have a natural key. Relatively frequently we may have composite keys. However, quite often we will not have any key present in the data at all. In this case we have to pick a different strategy such as using the row id or element sequence as a surrogate key.

The next decision is how we want to deal with duplicate data. In most cases we will want to keep the most recent data, but we are not necessarily aware of the ordering. In this case we will need to make a decision about how we want to deal with this. We may want to keep the first record, the last record, or we may want to keep all of the records.

The final decision is how we want to deal with missing data. In some cases we may want to keep the record, in other cases we may want to discard it. In some cases we may want to replace the missing data with a default value.

Having identified the key for each natural grouping of datapoints within the dataset (such as a row or container element), we can now create a record for each of these groups. The 'field_group' from from [Step 2](./Step-2-Indentify) also plays a part here.

At the end of this step, the data has been reduced to a number of individual records that each have a unique key and a set of fields as defined by the schema for that type of record. 

