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
Success  
```
{'viewReservationViewPage': {'_links': {'addCompanion': None,
                                        'cancel': None,
                                        'change': None,
                                        'checkIn': None,
                                        'checkInSessionToken': None,
                                        'earlyBird': None,
                                        'editPNRPassengers': [{'href': '/v1/mobile-air-booking/page/view-reservation/edit-pnr-passenger/ABC123',
                                                               'method': 'GET',
                                                               'query': {'first-name': 'First',
                                                                         'last-name': 'Last',
                                                                         'passenger-reference': '2'}}],
                                        'passportEmergencyContacts': None,
                                        'reaccom': None,
                                        'viewBoardingPassIssuance': None,
                                        'viewBoardingPositions': None,
                                        'viewStandbyList': None},
                             'bounds': [{'arrivalAirport': {'code': 'MDW',
                                                            'country': None,
                                                            'name': 'Chicago',
                                                            'state': 'IL'},
                                         'arrivalStatus': None,
                                         'arrivalStatusType': None,
                                         'arrivalTime': '16:50',
                                         'boundType': 'DEPARTING',
                                         'departureAirport': {'code': 'BLV',
                                                              'country': None,
                                                              'name': 'St. Louis MidAmerica',
                                                              'state': 'MO'},
                                         'departureDate': '2019-10-20',
                                         'departureStatus': None,
                                         'departureStatusType': None,
                                         'departureTime': '10:05',
                                         'fareType': 'WannaGetAway',
                                         'flights': [{'aircraftInfo': {'aircraftType': 'Boeing '
                                                                                       '737-700',
                                                                       'numberOfSeats': 143,
                                                                       'wifiSupported': True},
                                                      'number': '1234',
                                                      'wifiOnBoard': True},
                                                     {'aircraftInfo': {'aircraftType': 'Boeing '
                                                                                       '737-800',
                                                                       'numberOfSeats': 175,
                                                                       'wifiSupported': True},
                                                      'number': '2345',
                                                      'wifiOnBoard': True}],
                                         'isNextDayArrival': False,
                                         'passengerTypeCounts': {'adult': 1,
                                                                 'senior': 0},
                                         'standbyFlight': None,
                                         'stops': [{'airport': {'code': 'MDW',
                                                                'country': None,
                                                                'name': 'Chicago '
                                                                        '(Midway)',
                                                                'state': 'IL'},
                                                    'arrivalStatus': None,
                                                    'arrivalStatusType': None,
                                                    'arrivalTime': '11:45',
                                                    'changePlanes': True,
                                                    'departureStatus': None,
                                                    'departureStatusType': None,
                                                    'departureTime': '10:45',
                                                    'missingAirportDetails': False}],
                                         'travelTime': '1h 45m'}],
                             'checkInIneligibilityReason': None,
                             'companion': None,
                             'confirmationNumber': 'ABC123',
                             'dates': {'first': '2019-10-20', 'second': None},
                             'destinationAirport': {'code': 'MDW',
                                                    'country': None,
                                                    'name': 'Chicago (MDW)',
                                                    'state': 'IL'},
                             'destinationDescription': 'Chicago',
                             'greyBoxMessage': None,
                             'greyBoxPassengerMessage': None,
                             'hasAnyCancelledFlights': False,
                             'hasUnaccompaniedMinor': False,
                             'isCheckInEligible': False,
                             'isCheckedIn': False,
                             'isDynamicWaiver': False,
                             'isInternational': False,
                             'isNonRevPnr': False,
                             'isSwabiz': False,
                             'messages': None,
                             'originAirport': {'code': 'BLV',
                                               'country': None,
                                               'name': 'St. Louis MidAmerica',
                                               'state': 'MO'},
                             'pageHeader': 'BLV - MDW',
                             'passengers': [{'accountNumber': '012345678',
                                             'checkInIneligibilityReason': None,
                                             'hasAnyEarlyBird': False,
                                             'hasCompletePassportInfo': False,
                                             'isCheckInEligible': False,
                                             'isCheckedIn': False,
                                             'isUnaccompaniedMinor': False,
                                             'name': 'First Last',
                                             'passengerReference': '2'}],
                             'shareDetails': {'confirmationInfo': 'Confirmation '
                                                                  '#: ABC123',
                                              'flightInfo': [{'arrivalDateTime': '2019-10-20T16:50:00.000-05:00',
                                                              'arrivalInfo': 'Arrives: '
                                                                             '04:50 '
                                                                             'PM '
                                                                             'MDW',
                                                              'departureDateTime': '2019-10-20T10:05:00.000-06:00',
                                                              'departureInfo': 'Departs: '
                                                                               '10:05 '
                                                                               'AM '
                                                                               'BLV',
                                                              'flightInfo': 'Flight '
                                                                            '#: '
                                                                            '1234/2345',
                                                              'header': 'Departing '
                                                                        'Flight: '
                                                                        'Sun, '
                                                                        'Nov '
                                                                        '20, '
                                                                        '2019',
                                                              'stops': ['Stop: '
                                                                        'Chicago '
                                                                        '(Midway), '
                                                                        'IL. '
                                                                        'Change '
                                                                        'planes'],
                                                              'title': 'Southwest '
                                                                       'Flight '
                                                                       '1234/2345 '
                                                                       'St. Louis to '
                                                                       'Chicago (MDW)',
                                                              'travelTime': 'Travel '
                                                                            'time: '
                                                                            '1hr '
                                                                            '45 '
                                                                            'mins'}],
                                              'passengerInfo': 'Passenger '
                                                               'names: '
                                                               'First '
                                                               'Last',
                                              'subject': 'Southwest Flight '
                                                         '1234 St. Louis to '
                                                         'Chicago (MDW)'},
                             'shouldShowAddEarlyBirdButton': False}}
```

Error  
```
{'code': 400620389,
 'header': None,
 'httpStatusCode': 'BAD_REQUEST',
 'infoList': [{'key': 'AIS category: DATA',
               'value': 'Error:202 - Reservation not found'},
              {'key': 'AIS detail: source', 'value': 'Altea'},
              {'key': 'AIS detail: service', 'value': 'PNR_Retrieve'},
              {'key': 'AIS detail: version', 'value': '17_1'},
              {'key': 'AIS detail: code', 'value': '1929'},
              {'key': 'AIS detail: message', 'value': 'INVALID RECORD LOCATOR'},
              {'key': 'recordLocator', 'value': 'ABCI23'}],
 'message': 'Reservation could not be retrieved (i.e. record locator not found '
            'or invalid)',
 'messageKey': 'ERROR__AIR_RESERVATION__RECORD_LOCATOR_NOT_FOUND',
 'requestId': 'no-exp-id:made1up2guid3:unknown'}
```  


### Retrieve Check-in Data
**Request**  
Method: `GET`  
URL: `https://mobile.southwest.com/api/mobile-air-operations/v1/mobile-air-operations/page/check-in/<confirmation>`  
Query string parameters: 
`first-name`
`last-name`  

**Response**  
Success  
``

Error  
```
{'code': 404611301,
 'header': None,
 'httpStatusCode': 'NOT_FOUND',
 'infoList': [],
 'message': "We can't find this reservation. Please double-check your "
            'information',
 'messageKey': 'ERROR__AIR_TRAVEL__RESERVATION_NOT_FOUND',
 'requestId': 'no-exp-id:made1up2guid3:unknown'}
```  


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