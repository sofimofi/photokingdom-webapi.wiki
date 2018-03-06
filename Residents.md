## GET api/Residents
### Request formats
none

### Response formats
```javascript
[
  {
    "Id":1,
    "UserName":"John",
    "Gender":"M",
    "Email":"john@john.com",
    "Password":"password",
    "IsActive":1,
    "AvatarImagePath":null,
    "CityId":427
  },
  {
    "Id":2,
    "UserName":"Jane",
    "Gender":"F",
    "Email":"jane@jane.com",
    "Password":"password",
    "IsActive":1,
    "AvatarImagePath":"http://.../img/avatars/jane.png",
    "CityId":123
  },
  ...
]
```

## POST api/Residents
### Request formats
```javascript
{
  "UserName": "John",
  "Gender": "M",
  "Email": "john@john.com",
  "Password": "password",
  "IsActive": 1,
  "AvatarImagePath": "http://.../img/avatars/john.png",
  "CityId": 1
}
```

### Response formats

## POST api/Residents/Login
### Request Formats
```javascript
{
  "Email": "john@john.com",
  "Password": "password"
}
```

### Response formats
```javascript
{
  "CityName":"Toronto",
  "CityProvinceName":null,
  "CityCountryName":null,
  "Photos":[
  ],
  "Pings":[
  ],
  "AttractionPhotowarVotes":[
  ],
  "CountryPhotowarVotes":[
  ],
  "ContinentPhotowarVotes":[
  ],
  "ResidentAttractionOwns":[
  ],
  "ResidentCityOwns":[
  ],
  "ResidentProvinceOwns":[
  ],
  "ResidentCountryOwns":[
  ],
  "ResidentContinentOwns":[
  ],
  "RequestedCountryPhotowarPhotorequests":[
  ],
  "ReceivedCountryPhotowarPhotorequests":[
  ],
  "RequestedContinentPhotowarPhotorequests":[
  ],
  "ReceivedContinentPhotowarPhotorequests":[
  ],
  "Title":null,
  "Id":2,
  "UserName":"Wonho",
  "Gender":"M",
  "Email":"wonho@gmail.com",
  "Password":"password",
  "IsActive":1,
  "AvatarImagePath":null,
  "CityId":427
}
```