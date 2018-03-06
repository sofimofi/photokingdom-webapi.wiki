## GET api/Provinces
### Request formats
none

### Response formats
```javascript
[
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
]
```

## GET api/Provinces/{*id*}
### Request formats
id: integer

### Response formats
```javascript
{
  "Cities":[
    {
      "Id":1,
      "Name":"Airdrie",
      "ProvinceId":1
    },
    {
      "Id":2,
      "Name":"Athabasca",
      "ProvinceId":1
    },
    ...
  ],
  "Id":1,
  "Name":"Alberta",
  "CountryId":1
}
```