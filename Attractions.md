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