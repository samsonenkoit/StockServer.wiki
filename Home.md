Welcome to the StockServer wiki!

#Api

Base path:
/{host}/v1/api

## /token

Авторизация

header:

    Content-Type:application/x-www-form-urlencoded

Body:

     username:samsonenkoit@hotmail.com
     password:Smvmiwa89_
     grant_type:password

Response:
``` 
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI5NTYwYTRlNC05OWI2LTRlOWMtODZhZi1iZjg5YzY3NDdjYWEiLCJqdGkiOiI3ZjgwYmY3NS02YjdmLTRlMjItODc3Ny01NTkwOWRkNjY2YzMiLCJpYXQiOjE0ODQ3MzY1NzcsIm5iZiI6MTQ4NDczNjU3NywiZXhwIjoxNDg0NzQzNzc3fQ.di1CFAK8yDuRC2YZSiYr0JP7uzqRlFlvlc372vjI7U0",
  "expires_in": 7200
} 
```
***
