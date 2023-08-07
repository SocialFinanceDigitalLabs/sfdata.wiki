# Examples - Hierarchicial Data

Here are some examples of hierarchical data that may be a bit more complex to turn into relational data.

## Example 1 - Nested Records with keys

This is probably the idea example which should be simple to process. There the sub-object is a record in its own right, and has an identifier that can be used to link it back to the parent record. 

(In these examples the type could also be a primary key if only one phone number of each type is allowed - but let's assume you can have multiple mobiles for example)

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

