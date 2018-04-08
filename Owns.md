## GET api/Owns/Active/City?city={*city*}&province={*province*}&country={*country*}  
### Request formats
city: string  
province: string  
country: string  

### Response formats
Example: **api/Owns/Active/City?city=Toronto&province=Ontario&country=Canada**  
```javascript
{
  "ResidentUserName": "Wonho",
  "ResidentAvatarImagePath": "img/boy.png",
  "Id": 16,
  "StartOfOwn": "2018-04-07T14:59:26.997",
  "EndOfOwn": null,
  "Title": "Duke of Toronto",
  "ResidentId": 30,
  "CityId": 427
}
```

## GET api/Owns/Active/Province?province={*province*}&country={*country*}  
### Request formats 
province: string  
country: string  
  
### Response formats
Example: **api/Owns/Active/Province?province=Ontario&country=Canada**  
```javascript
{
  "ResidentUserName": "Wonho",
  "ResidentAvatarImagePath": "img/boy.png",
  "Id": 8,
  "StartOfOwn": "2018-04-07T14:59:27.09",
  "EndOfOwn": null,
  "Title": "Prince of Ontario",
  "ResidentId": 30,
  "ProvinceId": 9
}
```
  
## GET api/Owns/Active/Country?country={*country*}  
### Request formats 
country: string  
  
### Response formats
Example: **api/Owns/Active/Country?country=Canada**  
```javascript
{
  "ResidentUserName": "Wonho",
  "ResidentAvatarImagePath": "img/boy.png",
  "Id": 8,
  "StartOfOwn": "2018-04-07T14:59:27.187",
  "EndOfOwn": null,
  "Title": "King of Canada",
  "ResidentId": 30,
  "CountryId": 1
}
```

## GET api/Owns/Active/Continent?country={*country*}  
### Request formats 
country: string  

### Response formats
Example: **api/Owns/Active/Continent?country=Canada**  
```javascript
{
  "ResidentUserName": "Wonho",
  "ResidentAvatarImagePath": "img/boy.png",
  "Id": 8,
  "StartOfOwn": "2018-04-07T14:59:27.28",
  "EndOfOwn": null,
  "Title": "Emperor of North America",
  "ResidentId": 30,
  "ContinentId": 1
}
```