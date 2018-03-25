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
  "residentInPhotowar": -1, // extra info if residentId passed in URI string parameter (see below)  
  "Attraction": {
    "Id": 51,
    "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
    "Name": "CN Tower",
    "Lat": 43.6425662,
    "Lng": -79.3870568,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "residentHasVoted": -1, // extra info if residentId passed in URI string parameter (see below)  
      "Photo": {
        "Id": 29,
        "PhotoFilePath": "img/cntower1.jpg",
        "Lat": 43.742599487304688,
        "Lng": -79.487098693847656,
        "ResidentId": 27
      },
      "PhotoResidentUserName": "Sofia",
      "PhotoResidentAvatarImagePath": "img/girl.png",
      "ResidentVotesCount": 1,
      "Id": 29,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 29,
      "AttractionPhotowarId": 15
    },
    {
      "residentHasVoted": -1, // extra info if residentId passed in URI string parameter (see below)  
      "Photo": {
        "Id": 30,
        "PhotoFilePath": "img/cntower2.jpg",
        "Lat": 43.733600616455078,
        "Lng": -79.4220962524414,
        "ResidentId": 28
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 1,
      "Id": 30,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 30,
      "AttractionPhotowarId": 15
    }
  ],
  "Id": 15,
  "StartDate": "2018-03-25T02:40:14.097",
  "EndDate": "2018-03-28T02:40:14.097",
  "AttractionId": 51
}
```

## GET api/AttractionPhotowars/{*id*}/details?residentId={*residentId*}  
### Request formats
id: integer  
residentId: integer  
  
### Response formats  
  
Example for **api/AttractionPhotowars/{*id*}/details?residentId=27**  
```javascript
{
  "residentInPhotowar": 1, // 1 means resident 27 is part of this photowar
  "Attraction": {
    "Id": 51,
    "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
    "Name": "CN Tower",
    "Lat": 43.6425662,
    "Lng": -79.3870568,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "residentHasVoted": -1, // -1 is null, does not apply
      "Photo": {
        "Id": 29,
        "PhotoFilePath": "img/cntower1.jpg",
        "Lat": 43.742599487304688,
        "Lng": -79.487098693847656,
        "ResidentId": 27 // Resident's photo
      },
      "PhotoResidentUserName": "Sofia",
      "PhotoResidentAvatarImagePath": "img/girl.png",
      "ResidentVotesCount": 1,
      "Id": 29,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 29,
      "AttractionPhotowarId": 15
    },
    {
      "residentHasVoted": -1, // -1 is null, does not apply
      "Photo": {
        "Id": 30,
        "PhotoFilePath": "img/cntower2.jpg",
        "Lat": 43.733600616455078,
        "Lng": -79.4220962524414,
        "ResidentId": 28
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 1,
      "Id": 30,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 30,
      "AttractionPhotowarId": 15
    }
  ],
  "Id": 15,
  "StartDate": "2018-03-25T02:40:14.097",
  "EndDate": "2018-03-28T02:40:14.097",
  "AttractionId": 51
}
```  
  
Example for **api/AttractionPhotowars/{*id*}/details?residentId=29**  
```javascript
{
  "residentInPhotowar": 0, // 0 means Resident 29 is not part of this photowar
  "Attraction": {
    "Id": 51,
    "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
    "Name": "CN Tower",
    "Lat": 43.6425662,
    "Lng": -79.3870568,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "residentHasVoted": 0, // 0 means Resident 29 has not voted for this photo
      "Photo": {
        "Id": 29,
        "PhotoFilePath": "img/cntower1.jpg",
        "Lat": 43.742599487304688,
        "Lng": -79.487098693847656,
        "ResidentId": 27
      },
      "PhotoResidentUserName": "Sofia",
      "PhotoResidentAvatarImagePath": "img/girl.png",
      "ResidentVotesCount": 1,
      "Id": 29,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 29,
      "AttractionPhotowarId": 15
    },
    {
      "residentHasVoted": 1, // 1 means Resident 29 has voted for this photo
      "Photo": {
        "Id": 30,
        "PhotoFilePath": "img/cntower2.jpg",
        "Lat": 43.733600616455078,
        "Lng": -79.4220962524414,
        "ResidentId": 28
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 1,
      "Id": 30,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 30,
      "AttractionPhotowarId": 15
    }
  ],
  "Id": 15,
  "StartDate": "2018-03-25T02:40:14.097",
  "EndDate": "2018-03-28T02:40:14.097",
  "AttractionId": 51
}
```
