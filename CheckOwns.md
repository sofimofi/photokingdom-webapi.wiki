## GET api/CheckOwns
### Request formats
none

### Method Explanation
API will check for all AttractionPhotowars that have ended but have not yet received a decision. A decision will be made on who the winner is, and an Attraction Own will be created for the winning resident. Then, the method will recalibrate the rest of the owns in the hierarchy to adjust the new (if any) owns for the City, Province, Country, and Continent. 

### Response formats
The photowars that have been processed will be returned.  

```javascript
[
  {
    "residentInPhotowar": -1,
    "Attraction": {
      "Id": 22,
      "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
      "Name": "CN Tower",
      "Lat": 43.6425662,
      "Lng": -79.3870568,
      "IsActive": 1,
      "CityId": 427
    },
    "AttractionPhotowarUploads": [
      {
        "residentHasVoted": -1,
        "Photo": null,
        "PhotoResidentUserName": null,
        "PhotoResidentAvatarImagePath": null,
        "ResidentVotesCount": 0,
        "Id": 21,
        "IsWinner": 0,
        "IsLoser": 1,
        "PhotoId": 13,
        "AttractionPhotowarId": 11
      },
      {
        "residentHasVoted": -1,
        "Photo": {
          "Id": 14,
          "PhotoFilePath": "img/cntower2.jpg",
          "Lat": 43.733600616455078,
          "Lng": -79.4220962524414,
          "ResidentId": 14
        },
        "PhotoResidentUserName": "Wonho",
        "PhotoResidentAvatarImagePath": "img/boy.png",
        "ResidentVotesCount": 2,
        "Id": 22,
        "IsWinner": 1,
        "IsLoser": 0,
        "PhotoId": 14,
        "AttractionPhotowarId": 11
      }
    ],
    "Id": 11,
    "StartDate": "2018-03-01T00:00:00",
    "EndDate": "2018-03-04T00:00:00",
    "ExtendedDate": null,
    "AttractionId": 22
  },
  { ... }
]