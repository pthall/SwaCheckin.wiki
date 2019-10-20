A rough outline of the SWA API requests and responses.

### Request Headers
All requests require the key:
`X-API-KEY`  
The value is from `API-KEY` in [this static JavaScript](https://mobile.southwest.com/js/config.js).

### Retrieve Reservation
**Request**  
Method: `GET`  
URL: `https://mobile.southwest.com/api/mobile-air-booking/v1/mobile-air-booking/page/view-reservation/<confirmation>`  
Query string parameters: 
`first-name`
`last-name`  

**Response**  
``


### Retrieve Check-in Data
**Request**  
Method: `GET`  
URL: `https://mobile.southwest.com/api/mobile-air-operations/v1/mobile-air-operations/page/check-in/<confirmation>`  
Query string parameters: 
`first-name`
`last-name`  

**Response**  
``


### Check-in Reservation
**Request**  
Method: `POST`  
URL: `https://mobile.southwest.com/api/mobile-air-operations/v1/mobile-air-operations/page/check-in/`  
Request body:  
```
{'firstName': 'first_name',
 'lastName': 'last_name',
 'recordLocator': 'confirmation',
 'checkInSessionToken': 'checkin_token'}
``` 

**Response**  
``


### Retrieve Boarding Pass(es)
**Request**  
Method: `POST`  
URL: `https://mobile.southwest.com/api/mobile-air-operations/v1/mobile-air-operations/page/check-in/retrieve-boarding-pass/<confirmation>`  
Request body:  
```
{'firstName': 'first_name',
 'lastName': 'last_name',
 'recordLocator': 'confirmation',
 'travelerID': 'traveler_id'}
``` 

**Response**  
``