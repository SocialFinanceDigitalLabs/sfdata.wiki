# Pipeline Step 4 - Record Normalisation

Now that we have identified all the data and converted it to the correct type, we can now normalise the data. This means that we will be converting the data into a standard format that can be used by the pipeline.

This means creating records for each of the data points that we have identified. In some cases we may be missing data, in some cases we may have duplicates. We will need to deal with these issues as we go.

The first decision to make is how we want to key the data. Some datasets will have a primary key, some will have a natural key. Relatively frequently we may have composite keys. However, quite often we will not have any key present in the data at all. In this case we have to pick a different strategy such as using the row id or element sequence as a surrogate key.

The next decision is how we want to deal with duplicate data. In most cases we will want to keep the most recent data, but we are not necessarily aware of the ordering. In this case we will need to make a decision about how we want to deal with this. We may want to keep the first record, the last record, or we may want to keep all of the records.

The final decision is how we want to deal with missing data. In some cases we may want to keep the record, in other cases we may want to discard it. In some cases we may want to replace the missing data with a default value.

Having identified the key for each natural grouping of datapoints within the dataset (such as a row or container element), we can now create a record for each of these groups. The 'field_group' from from [Step 2](./Step-2-Indentify) also plays a part here.

At the end of this step, the data has been reduced to a number of individual records that each have a unique key and a set of fields as defined by the schema for that type of record. 

## Tabular Example

For a tabular example, this typically involves "collecting" (grouping) each row in an input table and finding the key(s) within
that row. 

Take the following example:

Assuming we have the following schema:

```yaml
records:
    person:
        id:
            type: int
            primary_key: true
        name:
            type: string
        address:
            type: string
    phone:
        person_id:
            type: int
            primary_key: true
            foreign_key: person.id
        type:
            primary_key: true
            type: string
        number:
            type: string
```

And the following input data:

| id | name | address | phone_type_1 | phone_number_1 | phone_type_2 | phone_number_2 |
|----|------|---------|------------|--------------|--|----------------|
| 1  | John Smith | 1 High Street | home | 01234 567890 | mobile | 07890 123456 |


```python
    StartRowEvent(row_index=0),
    ValueEvent(value=1, column_index=0, field_id='person.id'),
    ValueEvent(value="John Smith", column_index=1, field_id='person.name'),
    ValueEvent(value="1 High Street", column_index=2, field_id='person.address'),
    ValueEvent(value="home", column_index=3, field_id='phone.type', field_group="_1"),
    ValueEvent(value="01234 567890", column_index=4, field_id='phone.number', field_group="_1"),
    ValueEvent(value="mobile", column_index=5, field_id='phone.type', field_group="_2"),
    ValueEvent(value="07890 123456", column_index=6, field_id='phone.number', field_group="_2"),
    EndRowEvent(row_index=0),
```

As we collect this row, we find two different record types: person and phone. We also find two groups of records, _1 and _2 as well as the ungrouped ones. 

Based on this information, we can step through the records:

* record=person field=id value=1
  * this is a key field, we can skip for now
* record=person field=name value="John Smith"
  * check the current row to see if we have all the PKs for the person record. 
  * We do. 
  * Get or create that record and set the name field to "John Smith"
* record=person field=address value="1 High Street"
  * check the current row to see if we have all the PKs for the person record. 
  * We do. 
  * Get or create that record and set the address field to "1 High Street".
* record=phone field=type value="home"
  * this is a key field, we can skip for now
* record=phone field=number group="_1" value="01234 567890"
  * check the current row to see if we have all the PKs for the phone record in group _1 or ungrouped. 
  * We have type, but not person_id 
  * however, person_id is a foreign key to person.id which we do have
  * we can get the person record and use that. Get or create that record and set the number field to "01234 567890"
* etc ...




