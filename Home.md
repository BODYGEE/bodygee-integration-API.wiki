## General definitions
Placeholder | description | value
------------|-------------|--------
`BASE-URL-ID` | base URL to create your access_token | https://identity.service.bodygee.com  
`BASE-URL-API` | base URL of all API endpoints | https://integration.service.bodygee.com    
`CLIENT-SECRET` | your company specific secret |   

## Naming conventions
`club`: represents a location/gym of your company     
`coach`: employee / personal trainer who performs the 3D scan  
`member`: customer of your company who is scanned    

## Authentication: get `access_token`
The API is protected using JWT Bearer Authentication. You need to request an `access_token` before you can call the API.  
* [Request Access Token](https://github.com/BODYGEE/bodygee-integration-API/wiki/Authorization): `POST <BASE-URL-ID>/connect/token`  

## API endpoints
### Clubs / Locations
A club is a location within your entire company and created by Bodygee.
* [Get clubs](https://github.com/BODYGEE/bodygee-integration-API/wiki/Clubs): `GET <BASE-URL-API>/clubs` 

### Members
A member is your client / visitor of your club
* [Get list of members](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members): `GET <BASE-URL-API>/club/{clubId}/members`  
* [Add new member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members): `POST <BASE-URL-API>/club/{clubId}/members/add`  
* [Get a member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members): `GET <BASE-URL-API>/club/{clubId}/member/{memberId}`  
* [Edit a member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members): `POST <BASE-URL-API>/club/{clubId}/member/{memberId}/edit`  