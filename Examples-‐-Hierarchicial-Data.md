Here are some examples of hierarchical data that may be a bit more complex to turn into relational data. There's also a schema for each example where the `type` of each field and other possible variables have been hidden for simplification.

## Example 1 - Nested Records with keys

This is probably the idea example which should be simple to process. There the sub-object is a record in its own right, and has an identifier that can be used to link it back to the parent record. 

(In these examples the type could also be a primary key if only one phone number of each type is allowed - but let's assume you can have multiple mobiles for example)

The relational structure for these examples are:

Person:

| id | name | address |
|----|------|---------|
| 1  | John Smith | 1 High Street |

Phone:

| id | person_id | type | number |
|----|-----------|------|--------|
| 1  | 1         | home | 01234 567890 |
| 2  | 1         | mobile | 07890 123456 |

### dataset

```yaml
records:
  "1":
    name: John Smith
    address: 1 High Street
    phone:
      "1":
        type: home
        number: 01234 567890
      "2":
        type: mobile
        number: 07890 123456
```

### schema

We can use `key()` to indicate that the path of an element should be it's key (the `id` in this case).

```yaml
records:
  person:
    path: records/*
      fields:
        id:
          path: key()
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/*/phone
      fields:
        id:
          path: key()
          primary_key: true
        type:
          path: type
        number:
          path: number
```

## Example 2 - Nested Records with no keys

### dataset

```yaml
records:
  - id: 1
    name: John Smith
    address: 1 High Street
    phone:
      - id: 1
        type: home
        number: 01234 567890
      - id: 2
        type: mobile
        number: 07890 123456
 ```

### schema

In this case, `id` has it's one identifier, so the path follows the same logic as the other fields.

```yaml
records:
  person:
    path: records/*
      fields:
        id:
          path: id
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/*/phone
      fields:
        id:
          path: id
          primary_key: true
        type:
          path: type
        number:
          path: number
```

## Example 3 - No ID

In this case we have to use an ID generator, e.g. the SHA of the record or an uuid. 

### dataset

```yaml
records:
  - id: 1
    name: John Smith
    address: 1 High Street
    phone:
      - type: home
        number: 01234 567890
      - type: mobile
        number: 07890 123456
 ```

### schema

If we want to use an uuid generator for the phone `id`, the schema would be something like:

```yaml
records:
  person:
    path: records/*
      fields:
        id:
          path: id
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/*/phone
      fields:
        id:
          primary_key: true
          generator: uuid
        type:
          path: type
        number:
          path: number
```

## Example 4 - ID after nested records

### dataset

```yaml
records:
  - name: John Smith
    address: 1 High Street
    phone:
      - type: home
        number: 01234 567890
      - type: mobile
        number: 07890 123456
    id: 1
 ```

### schema

The schema in this example would be the same as in the example 3.

## Example 5 - Composite ID

### dataset

```yaml
records:
  - name: John Smith
    address: 1 High Street
    phone:
    - type: home
      number: 01234 567890
    - type: mobile
      number: 07890 123456
    companyID: 1
    companyPersonID: 1
```

### schema

```yaml
records:
  person:
    path: records/*
      fields:
        companyID:
          path: companyID
          primary_key: true
        companyPersonID:
          path: companyPersonID
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/*/phone
      fields:
        id:
          generator: uuid
          primary_key: true
        type:
          path: type
        number:
          path: number
```



## Example 6 - Nested ID

### dataset

```yaml
records:
  - name: John Smith
    address: 1 High Street
    identifiers:
      unique_id: 1
      other_id: "not unique"
    phone:
    - type: home
      number: 01234 567890
    - type: mobile
      number: 07890 123456
```

### schema

```yaml
records:
  person:
    path: records/*
      fields:
        unique_id:
          path: identifiers/unique_id
          primary_key: true
        other_id:
          path: identifiers/other_id
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/*/phone
      fields:
        id:
          generator: uuid
          primary_key: true
        type:
          path: type
        number:
          path: number
```


## XML Attributes

```xml
<records>
  <record id="1">
    <name>John Smith</name>
    <address>1 High Street</address>
    <phone id="1">
      <type>home</type>
      <number>01234 567890</number>
    </phone>
    <phone id="2">
      <type>mobile</type>
      <number>07890 123456</number>
    </phone>
  </record>
```

## XML Attributes and Nested List

In this case we have a field called `number` which is not expressed directly in the XML.

### dataset

```xml
<records>
  <record id="1">
    <name>John Smith</name>
    <address>1 High Street</address>
    <phones>
      <phone type="home">01234 567890</phone>
      <phone type="mobile">07890 123456</phone>
    </phones>
  </record>
```

### schema

to identify xml attributes we can use the `@` notation in the path. If we just want to reference the text in a particular node, we can just use the `.` notation.

```yaml
records:
  person:
    path: records/record
      fields:
        id:
          path: @id
          primary_key: true
        name:
          path: name
        address:
          path: address
  phone:
    path: records/record/phones/phone
      fields:
        id:
          generator: uuid
          primary_key: true
        type:
          path: @type
        number:
          path: .
```
