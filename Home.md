## General definitions
Placeholder | description | value
------------|-------------|--------
`BASE-URL-ID` | base URL to create your access_token | https://id.service.bodygee.com  
`BASE-URL-API` | base URL of all API endpoints | https://integration.service.bodygee.com    
`CLIENT-SECRET` | your company specific secret |   

## Naming conventions
`location`: represents a location of your company     
`coach`: employee / personal trainer who performs the 3D scan  
`member`: customer of your company who is scanned    

## Authentication: get `access_token`
The API is protected using JWT Bearer Authentication. You need to request an `access_token` before you can call the API.  
* [Request Access Token](https://github.com/BODYGEE/bodygee-integration-API/wiki/Authorization): `POST <BASE-URL-ID>/connect/token`  

## API endpoints
### Clubs / Locations
A club is a location within your entire company and created by Bodygee.
* Get locations: `GET <BASE-URL-API>/clubs` 

### Members
A member is your client / visitor of your club
* Get list of members: `POST <BASE-URL-API>/club/{club_id}/members`   
* Add new member: `POST <BASE-URL-API>/club/{club_id}/members/add`  
* Get a member: `POST <BASE-URL-API>/club/{club_id}/member/{member_id}`  
* Edit a member: `POST <BASE-URL-API>/club/{club_id}/member/{member_id}/edit`  