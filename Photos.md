## GET api/Photos/{*id*}/details    
### Request formats
id: int  
  
### Response formats
```javascript
{
  "ResidentUserName": "Wonho",
  "ResidentAvatarImagePath": "img/boy.png",
  "AttractionPhotowarUploads": [ // all AttractionPhotowars that the photo has taken part in
    {
      "AttractionPhotowar": {
        "Id": 15,
        "StartDate": "2018-03-25T02:40:14.0966667",
        "EndDate": "2018-03-28T02:40:14.0966667",
        "AttractionId": 51
      },
      "ResidentVotesCount": 1, // the number of votes for this photo in the AttractionPhotowar
      "AttractionPhotowarAttractionName": "CN Tower",
      "Id": 30,
      "IsWinner": null,
      "IsLoser": null,
      "PhotoId": 30,
      "AttractionPhotowarId": 15
    }
  ],
  "CountryPhotowarUploads": [
    
  ],
  "ContinentPhotowarUploads": [
    
  ],
  "CountryPhotowarRequestedphotoUploads": [
    
  ],
  "ContinentPhotowarRequestedphotoUploads": [
    
  ],
  "Id": 30,
  "PhotoFilePath": "img/cntower2.jpg",
  "Lat": 43.733600616455078,
  "Lng": -79.4220962524414,
  "ResidentId": 28
}
```

