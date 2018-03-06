## GET api/Continents
### Request formats
none

### Response formats
```javascript
[
  {
    "Id":1,
    "Name":"North America"
  },
  {
    "Id":2,
    "Name":"Europe"
  },
  ...
]
```

## GET api/Continents/{*id*}
### Request formats
id: integer

### Response formats
```javascript
{
  "Countries":[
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
  ],
  "Id":1,
  "Name":"North America"
}
```