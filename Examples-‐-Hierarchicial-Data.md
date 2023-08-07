Here are some examples of hierarchical data that may be a bit more complex to turn into relational data.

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

## Example 2 - Nested Records with no keys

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

## Example 3 - No ID

In this case we have to use an ID generator, e.g. the SHA of the record. 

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

## Example 4 - ID after nested records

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

## Example 5 - Composite ID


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

## Example 6 - Nested ID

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

