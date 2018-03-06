## GET api/Cities
### Request formats
none

### Response formats
```javascript
[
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
]
```

## GET api/Cities/{*id*}
### Request formats
id: integer

### Response formats
```javascript
{
  "Id":1,
  "Name":"Airdrie",
  "ProvinceId":1
}
```