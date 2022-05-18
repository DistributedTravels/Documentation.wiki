# Services
## Offers
## Reservations
## Hotels
## Transports
### Commands
* BookTravelEvent - command, which marks seats as purchased for an existing reservation of seats.
* GetAvailableDestinationsEvent - command, which requests a list of available destinations by provided by Tour Operator transport means (here flights).
* GetAvailableSourcesEvent - command, which requests a list of available departure cities.
* GetAvailableTravelsEvent - command, which requests available travels for given criteria and responds with a list of travels that match the criteria. Possible criteria are: departure time, source, destination, available seats or specific travel id to request specific travel's details.
* ReserveTravelEvent - command, which marks specified number of seats in specified travel as reserved till a purchase is made or reservation is lifted.
* UnbookTravelEvent - command, which retracts a purchase of seats for a flight.
* UnreserveTravelEvent - command, which lifts a reservation for seats for specified flight
### Responses
* GetAvailableDestinationsReplyEvent - data message, a response to GetAvailableDestinationsEvent command, transferring names of available destinations.
* GetAvailableSourcesReplyEvent - data message, a response to GetAvailableSourcesEvent command, transferring names of available departure cities.
* GetAvailableTravelsReplyEvent - data message, a response to GetAvailableTravelsEvent command, transferring data about travels that met the criteria, the transferred data is: travel id, source, destination, departure time, available seats and price.
* ReserveTravelReplyEvent - data message, a response to ReserveTravelEvent command, transferring status of reservation (success or failure) and price for seats in reserved travel.
## Payments
### Commands
* ProcessPaymentEvent - command, which begins payment simulation, it requires credit card credentials as information together with the price to be charged
### Responses
* ProcessPaymentReplyEvent - data message, a response to ProcessPaymentEvent, returns the state of completeness of payment. Possible states are: ACCEPTED, INVALID_CARD_CREDENTIALS, LIMITS_TOO_LOW.
## WebAPI
### RESTful Endpoints