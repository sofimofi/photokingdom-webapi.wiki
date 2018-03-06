## GET api/Countries
### Request formats
none

### Response formats
```javascript
[
  {
    "Id":1,
    "Name":"Canada",
    "ContinentId":1
  },
  {
    "Id":2,
    "Name":"United States of America",
    "ContinentId":1
  },
  ...
]
```

## GET api/Countries/{*id*}
### Request formats
id: integer

### Response formats
```javascript
{
  "Provinces":[
    {
      "Id":1,
      "Name":"Alberta",
      "CountryId":1
    },
    {
      "Id":2,
      "Name":"British Columbia",
      "CountryId":1
    },
    ...
  ],
  "Id":1,
  "Name":"Canada",
  "ContinentId":1
}
```