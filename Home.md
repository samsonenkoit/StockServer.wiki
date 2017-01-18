Welcome to the StockServer wiki!

Base path:
/{host}/v1/api

В заголовок запросов к методам требующим авторизацию необходимо вставлять
```
Authorization:bearer {token}
```

## /token

Авторизация

Post

Header:

```
Content-Type:application/x-www-form-urlencoded
```

Body:
```
username:samsonenkoit@hotmail.com
password:Smvmiwa89_
grant_type:password
```

Response:
``` 
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI5NTYwYTRlNC05OWI2LTRlOWMtODZhZi1iZjg5YzY3NDdjYWEiLCJqdGkiOiI3ZjgwYmY3NS02YjdmLTRlMjItODc3Ny01NTkwOWRkNjY2YzMiLCJpYXQiOjE0ODQ3MzY1NzcsIm5iZiI6MTQ4NDczNjU3NywiZXhwIjoxNDg0NzQzNzc3fQ.di1CFAK8yDuRC2YZSiYr0JP7uzqRlFlvlc372vjI7U0",
  "expires_in": 7200
} 
```

## place/getbypoint

Возвращает все заведение в указанной области

Get

Authorization: true

Query:
```
lat=54.984981&lon=73.375702&radius=123&limit=2
```
Response:
```
{
  "latitude": 54.984981,
  "longitude": 73.375702,
  "radius": 123,
  "items": [
    {
      "id": 1,
      "name": "T1",
      "geoLocation": {
        "latitude": 54.984987,
        "longitude": 73.375703
      }
    },
    {
      "id": 2,
      "name": "1",
      "geoLocation": {
        "latitude": 54.984987,
        "longitude": 73.375703
      }
    }
  ]
}
```

##offer/getbypoint

Получение предложений в указанной области

Get

Authorization: true

Query:
```
lat=54.984981&lon=73.375702&radius=123&limit=10
```

Response:
```
{
  "latitude": 54.984981,
  "longitude": 73.375702,
  "radius": 123,
  "items": [
    {
      "price": 11,
      "isActive": true,
      "availableAmount": 3,
      "id": 2,
      "placeId": 2,
      "title": "Test offer1",
      "description": "Test offer1",
      "logoUrl": null
    }
  ]
}
```

##offer/buy

Покупка предложения

Post

Authorization: true

Body:
```
OfferId:3
Amount:1
```

Response:
Success: 

HttpStatus: 200

Error: вернется ошибка вида
```
{
  "id": 102,
  "message": null
}
```
101 - не хватило денег

102 - не достаточно продукта

***
