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

## GET api/Residents/{id}  
### Request format
id: integer  
  
### Response format  
```javascript
{
  "CityName": "Toronto",
  "CityProvinceName": "Ontario",
  "CityProvinceCountryName": "Canada",
  "CityProvinceCountryContinentName": "North America",
  "Photos": [
    
  ],
  "Pings": [
    
  ],
  "AttractionPhotowarVotes": [
    
  ],
  "CountryPhotowarVotes": [
    
  ],
  "ContinentPhotowarVotes": [
    
  ],
  "ResidentAttractionOwns": [
    {
      "Id": 22,
      "StartOfOwn": "2018-04-01T14:04:26.4433333",
      "EndOfOwn": null,
      "Title": "Lord of Dan Iannuzzi Park",
      "ResidentId": 10,
      "AttractionId": 18
    },
    {
      "Id": 23,
      "StartOfOwn": "2018-04-01T14:04:26.4433333",
      "EndOfOwn": null,
      "Title": "Lord of Shoreham Park",
      "ResidentId": 10,
      "AttractionId": 19
    },
    {
      "Id": 27,
      "StartOfOwn": "2018-04-01T14:06:14.3733333",
      "EndOfOwn": null,
      "Title": "Lord of CN Tower",
      "ResidentId": 10,
      "AttractionId": 15
    }
  ],
  "ResidentCityOwns": [
    {
      "Id": 11,
      "StartOfOwn": "2018-04-01T14:08:00.94",
      "EndOfOwn": null,
      "Title": "Duke of Toronto",
      "ResidentId": 10,
      "CityId": 427
    }
  ],
  "ResidentProvinceOwns": [
    {
      "Id": 3,
      "StartOfOwn": "2018-04-01T14:08:35.4866667",
      "EndOfOwn": null,
      "Title": "Prince of Ontario",
      "ResidentId": 10,
      "ProvinceId": 9
    }
  ],
  "ResidentCountryOwns": [
    {
      "Id": 3,
      "StartOfOwn": "2018-04-01T14:08:49.99",
      "EndOfOwn": null,
      "Title": "King of Canada",
      "ResidentId": 10,
      "CountryId": 1
    }
  ],
  "ResidentContinentOwns": [
    {
      "Id": 3,
      "StartOfOwn": "2018-04-01T14:08:58.9766667",
      "EndOfOwn": null,
      "Title": "Emperor of North America",
      "ResidentId": 10,
      "ContinentId": 1
    }
  ],
  "RequestedCountryPhotowarPhotorequests": [
    
  ],
  "ReceivedCountryPhotowarPhotorequests": [
    
  ],
  "RequestedContinentPhotowarPhotorequests": [
    
  ],
  "ReceivedContinentPhotowarPhotorequests": [
    
  ],
  "Title": "Lord of Dan Iannuzzi Park",
  "Id": 10,
  "UserName": "Wonho",
  "Gender": "M",
  "Email": "wonho@gmail.com",
  "Password": "password",
  "IsActive": 1,
  "AvatarImagePath": "img/boy.png",
  "CityId": 427
}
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