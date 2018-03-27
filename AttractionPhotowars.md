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
  
Example for **api/AttractionPhotowars/15/details?residentId=27**  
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
  
Example for **api/AttractionPhotowars/15/details?residentId=29**  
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
  
## GET api/AttractionPhotowars/{*id*}/AddVote?residentId={*residentId*}&photoUploadId={*photoUploadId*}  
### Request formats
id: integer  
residentId: integer  
photoUploadId: integer    
  
### Response formats  
  
Example for **api/AttractionPhotowars/16/AddVote?residentId=27&photoUploadId=31**  
```javascript
{
  "residentInPhotowar": 0,
  "Attraction": {
    "Id": 52,
    "googlePlaceId": "ChIJs6Elz500K4gRT1jWAsHIfGE",
    "Name": "Casa Loma",
    "Lat": 43.67803709999999,
    "Lng": -79.4094439,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "residentHasVoted": 1, // Resident 27 vote is added to PhotoUpload 31
      "Photo": {
        "Id": 31,
        "PhotoFilePath": "img/casaloma1.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 28
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 2,
      "Id": 31,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 31,
      "AttractionPhotowarId": 16
    },
    {
      "residentHasVoted": 0, // if Resident 27 previously voted for PhotoUpload 32, vote is removed
      "Photo": {
        "Id": 32,
        "PhotoFilePath": "img/casaloma2.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 29
      },
      "PhotoResidentUserName": "Zhihao",
      "PhotoResidentAvatarImagePath": "img/3.png",
      "ResidentVotesCount": 0,
      "Id": 32,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 32,
      "AttractionPhotowarId": 16
    }
  ],
  "Id": 16,
  "StartDate": "2018-03-25T02:40:14.12",
  "EndDate": "2018-03-28T02:40:14.12",
  "AttractionId": 52
}
```
  
## GET api/AttractionPhotowars/{*id*}/RemoveVote?residentId={*residentId*}&photoUploadId={*photoUploadId*}  
### Request formats
id: integer  
residentId: integer  
photoUploadId: integer    
  
### Response formats  
  
Example for **api/AttractionPhotowars/16/RemoveVote?residentId=27&photoUploadId=31**  
```javascript
{
  "residentInPhotowar": 0,
  "Attraction": {
    "Id": 52,
    "googlePlaceId": "ChIJs6Elz500K4gRT1jWAsHIfGE",
    "Name": "Casa Loma",
    "Lat": 43.67803709999999,
    "Lng": -79.4094439,
    "IsActive": 1,
    "CityId": 427
  },
  "AttractionPhotowarUploads": [
    {
      "residentHasVoted": 0, // Resident 27 vote is removed from Photo Upload 31
      "Photo": {
        "Id": 31,
        "PhotoFilePath": "img/casaloma1.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 28
      },
      "PhotoResidentUserName": "Wonho",
      "PhotoResidentAvatarImagePath": "img/boy.png",
      "ResidentVotesCount": 1,
      "Id": 31,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 31,
      "AttractionPhotowarId": 16
    },
    {
      "residentHasVoted": 0,
      "Photo": {
        "Id": 32,
        "PhotoFilePath": "img/casaloma2.jpg",
        "Lat": 43.218101501464844,
        "Lng": -79.989501953125,
        "ResidentId": 29
      },
      "PhotoResidentUserName": "Zhihao",
      "PhotoResidentAvatarImagePath": "img/3.png",
      "ResidentVotesCount": 0,
      "Id": 32,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 32,
      "AttractionPhotowarId": 16
    }
  ],
  "Id": 16,
  "StartDate": "2018-03-25T02:40:14.12",
  "EndDate": "2018-03-28T02:40:14.12",
  "AttractionId": 52
}
```
