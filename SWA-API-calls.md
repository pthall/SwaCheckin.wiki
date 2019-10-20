A rough outline of the SWA API requests and responses.

#### Request Headers
All requests require the key:
`X-API-KEY`
The value is from `API-KEY` in [this static JavaScript](https://mobile.southwest.com/js/config.js).

#### Retrieve Reservation
Method: GET
URL: https://mobile.southwest.com/api/mobile-air-booking/v1/mobile-air-booking/page/view-reservation/**<confirmation>**