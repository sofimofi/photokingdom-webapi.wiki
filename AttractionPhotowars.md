## GET api/AttractionPhotowars
### Request formats
none

### Response formats
```javascript
[
  {
    "Id": 9,
    "StartDate": "2018-03-19T22:34:54.597",
    "EndDate": "2018-03-22T22:34:54.597",
    "AttractionId": 30
  },
  {
    "Id": 10,
    "StartDate": "2018-03-19T22:34:54.607",
    "EndDate": "2018-03-22T22:34:54.607",
    "AttractionId": 31
  },
  ...
]
```

## GET api/AttractionPhotowars/{*id*}/details
### Request formats
id: integer

### Response formats
```javascript
{
  "Attraction": {
    "Id": 31,
    "googlePlaceId": "ChIJs6Elz500K4gRT1jWAsHIfGE",
    "Name": "Casa Loma",
    "Lat": 43.67803709999999,
    "Lng": -79.4094439,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "Photo": {
        "Id": 19,
        "PhotoFilePath": "img/casaloma1.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 16
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 2,
      "Id": 19,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 19,
      "AttractionPhotowarId": 10
    },
    {
      "Photo": {
        "Id": 20,
        "PhotoFilePath": "img/casaloma2.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 17
      },
      "PhotoResidentUserName": "Zhihao",
      "PhotoResidentAvatarImagePath": "img/3.png",
      "ResidentVotesCount": 0,
      "Id": 20,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 20,
      "AttractionPhotowarId": 10
    }
  ],
  "Id": 10,
  "StartDate": "2018-03-19T22:34:54.607",
  "EndDate": "2018-03-22T22:34:54.607",
  "AttractionId": 31
}
```