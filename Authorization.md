# Request Access Token
request new access token by using <CLIENT_SECRET>  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `<BASE-URL-ID>/connect/token`  
**Method**| POST  
**Header**| `Content-Type: application/x-www-form-urlencoded`  
. | `Authorization: Basic <CLIENT-SECRET>`  
**Body**| `grant_type: client_credentials`  
.| `scope: bodygee-integrations offline_access`  

### Success Responses
Response Code: `200 OK`
```
{  
    "access_token": "ACCESS-TOKEN",  
    "expires_in": 3600,  
    "token_type": "Bearer",  
    "refresh_token": "REFRESH-TOKEN"  
}

```
### Success Responses
```
Response Code: `400 Bad Request`  
{  
    "error": "invalid_grant",  
    "error_description": "Invalid password"  
}  
```


# refresh access-token
_get new access token by sending refresh token (one time only)_  
URL: BASE-URL-AUTH/connect/token  
Method: POST  
Header:  
* Content-Type: application/x-www-form-urlencoded  
* Authorization: Basic CLIENT-SECRET  

Body:  
* grant_type: refresh_token  
* refresh_token: REFRESH-TOKEN  

Response 200 (“Content-type : application/json“)  
{  
    "access_token": "ACCESS-TOKEN",  
    "expires_in": 3600,  
    "token_type": "Bearer",  
    "refresh_token": "REFRESH-TOKEN"  
}

## Used Framework
The IdentityServer is used as token service.  
[See Reference](http://docs.identityserver.io/en/latest/endpoints/token.html)