## GET api/Attractions
### Request formats
none

### Response formats
```javascript
[
  {
    "Id": 15,
    "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
    "Name": "CN Tower",
    "Lat": 43.6425662,
    "Lng": -79.3870568,
    "IsActive": 1,
    "CityId": 427
  },
  {
    "Id": 16,
    "googlePlaceId": "ChIJs6Elz500K4gRT1jWAsHIfGE",
    "Name": "Casa Loma",
    "Lat": 43.67803709999999,
    "Lng": -79.4094439,
    "IsActive": 1,
    "CityId": 427
  },
  ...
]
```
  
## GET api/Attractions/{*id*}  
### Request formats
id: int  
  
### Response formats
```javascript
{
  "Id": 15,
  "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
  "Name": "CN Tower",
  "Lat": 43.6425662,
  "Lng": -79.3870568,
  "IsActive": 1,
  "CityId": 427
}
```

## GET api/Attractions/{*id*}/details    
### Request formats
id: int  
  
### Response formats
```javascript
{
  "CityName": "Toronto",
  "CityProvinceCountryName": null,
  "QueuedUploads": [
    
  ],
  "AttractionPhotowars": [
    {
      "Id": 5,
      "StartDate": "2018-03-18T21:25:32.5766667",
      "EndDate": "2018-03-21T21:25:32.5766667",
      "AttractionId": 15
    }
  ],
  "Owners": [
    {
      "Id": 17,
      "StartOfOwn": "2018-03-18T21:25:32.6866667",
      "EndOfOwn": null,
      "Title": "Lady of CN Tower",
      "ResidentId": 9,
      "AttractionId": 15
    }
  ],
  "Id": 15,
  "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
  "Name": "CN Tower",
  "Lat": 43.6425662,
  "Lng": -79.3870568,
  "IsActive": 1,
  "CityId": 427
}
```
  
## GET api/Attractions/googlePlaceId/{*id*}   
### Request formats
id: string  

### Response formats
```javascript
{
  "Id": 15,
  "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
  "Name": "CN Tower",
  "Lat": 43.6425662,
  "Lng": -79.3870568,
  "IsActive": 1,
  "CityId": 427
}
```

## GET api/Attractions/googlePlaceId/{*id*}/details     
### Request formats
id: string  

### Response formats  
```javascript
{
  "CityName": "Toronto",
  "CityProvinceCountryName": null,
  "QueuedUploads": [
    
  ],
  "AttractionPhotowars": [
    {
      "Id": 5,
      "StartDate": "2018-03-18T21:25:32.5766667",
      "EndDate": "2018-03-21T21:25:32.5766667",
      "AttractionId": 15
    }
  ],
  "Owners": [
    {
      "Id": 17,
      "StartOfOwn": "2018-03-18T21:25:32.6866667",
      "EndOfOwn": null,
      "Title": "Lady of CN Tower",
      "ResidentId": 9,
      "AttractionId": 15
    }
  ],
  "Id": 15,
  "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
  "Name": "CN Tower",
  "Lat": 43.6425662,
  "Lng": -79.3870568,
  "IsActive": 1,
  "CityId": 427
}
```
  
## GET api/Attractions/{*id*}/WinningPhotos  
### Request formats
id: int  
  
### Response formats
```javascript  
[
  {
    "ResidentUserName": "Sofia",
    "ResidentAvatarImagePath": "img/girl.png",
    "Votes": 2,
    "WinningDate": "2018-03-09T00:00:00",
    "Id": 53,
    "PhotoFilePath": "img/cntower1.jpg",
    "Lat": 43.742599487304688,
    "Lng": -79.487098693847656,
    "ResidentId": 29
  },
  {
    "ResidentUserName": "Wonho",
    "ResidentAvatarImagePath": "img/boy.png",
    "Votes": 2,
    "WinningDate": "2018-03-04T00:00:00",
    "Id": 54,
    "PhotoFilePath": "img/cntower2.jpg",
    "Lat": 43.733600616455078,
    "Lng": -79.4220962524414,
    "ResidentId": 30
  }
]
```

## GET api/Attractions/{*id*}/Photowars  
### Request formats
id: int  
  
### Response formats
```javascript
[
  {
    "Attraction": null,
    "AttractionPhotowarUploads": [
      {
        "Photo": {
          "Id": 13,
          "PhotoFilePath": "img/cntower1.jpg",
          "Lat": 43.742599487304688,
          "Lng": -79.487098693847656,
          "ResidentId": 13
        },
        "PhotoResidentUserName": "Sofia",
        "PhotoResidentAvatarImagePath": "img/girl.png",
        "ResidentVotesCount": 1,
        "residentHasVoted": -1,
        "Id": 17,
        "IsWinner": null,
        "IsLoser": null,
        "PhotoId": 13,
        "AttractionPhotowarId": 9
      },
      {
        "Photo": {
          "Id": 14,
          "PhotoFilePath": "img/cntower2.jpg",
          "Lat": 43.733600616455078,
          "Lng": -79.4220962524414,
          "ResidentId": 14
        },
        "PhotoResidentUserName": "Wonho",
        "PhotoResidentAvatarImagePath": "img/boy.png",
        "ResidentVotesCount": 1,
        "residentHasVoted": -1,
        "Id": 18,
        "IsWinner": null,
        "IsLoser": null,
        "PhotoId": 14,
        "AttractionPhotowarId": 9
      }
    ],
    "residentInPhotowar": -1,
    "Id": 9,
    "StartDate": "2018-04-01T14:35:15.873",
    "EndDate": "2018-04-04T14:35:15.873",
    "ExtendedDate": null,
    "AttractionId": 22
  },
  {
    "Attraction": null,
    "AttractionPhotowarUploads": [
      {
        "Photo": {
          "Id": 13,
          "PhotoFilePath": "img/cntower1.jpg",
          "Lat": 43.742599487304688,
          "Lng": -79.487098693847656,
          "ResidentId": 13
        },
        "PhotoResidentUserName": "Sofia",
        "PhotoResidentAvatarImagePath": "img/girl.png",
        "ResidentVotesCount": 0,
        "residentHasVoted": -1,
        "Id": 21,
        "IsWinner": 0,
        "IsLoser": 1,
        "PhotoId": 13,
        "AttractionPhotowarId": 11
      },
      {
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
        "residentHasVoted": -1,
        "Id": 22,
        "IsWinner": 1,
        "IsLoser": 0,
        "PhotoId": 14,
        "AttractionPhotowarId": 11
      }
    ],
    "residentInPhotowar": -1,
    "Id": 11,
    "StartDate": "2018-03-01T00:00:00",
    "EndDate": "2018-03-04T00:00:00",
    "ExtendedDate": null,
    "AttractionId": 22
  }
]
```

## GET api/Attractions/mapview?maxLat={*maxLat*}&minLat={*minLat*}&maxLng={*maxLng*}&minLng={*minLng*}  
### Request formats
maxLat: double  
minLat: double  
maxLng: double  
minLng: double  


### Response formats
```javascript
[
  {
    "Owners": [
      {
        "ResidentUserName": "Sofia",
        "ResidentAvatarImagePath": "img/girl.png",
        "Id": 29,
        "StartOfOwn": "2018-03-19T22:34:55.11",
        "EndOfOwn": null,
        "Title": "Lady of CN Tower",
        "ResidentId": 15,
        "AttractionId": 30
      }
    ],
    "AttractionPhotowars": [
      {
        "Id": 9,
        "StartDate": "2018-03-19T22:34:54.5966667",
        "EndDate": "2018-03-22T22:34:54.5966667",
        "AttractionId": 30
      }
    ],
    "Id": 30,
    "googlePlaceId": "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
    "Name": "CN Tower",
    "Lat": 43.6425662,
    "Lng": -79.3870568,
    "IsActive": 1,
    "CityId": 427
  },
  ... 
]
```