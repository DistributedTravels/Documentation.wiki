# Inter-service classes
## Models
# Intra-service classes
Event Consumers are classes which job is handling incoming events accordingly to the type of event. All of them implement IConsumer interface provided by MassTransit for RabbitMQ.

Data Transfer Object (DTO) class is a class used for transferring data between different services inside RabbitMQ messages.

## Offers
## Reservations
## Hotels
[[/images/class_diags/Hotels.png|alt="Hotel Service Class Diagram"]]

Group of classes presented on the left side are Entity Framework object-relational mapping classes, whose role is creation and access to the database. Function of all these classes, except HotelContext, is to map their structure into database tables.
* HotelContext inherits DbContext - it's used for database connection and access
* Hotel - specifies hotels available in the service and information about them: name, country, facilities
* Room - broaden information about hotels by types of rooms which can be reserved in each hotel
* Reservation - store informations about reservations made upon rooms in hotels by users

On the right side are presented Event Consumers classes. Each consumer handles adequate events presented below:
* GetHotelsEvent
* GetInfoFromHotelEvent
* ReserveRoomsEvent
* UnreserveRoomsEvent

AdditionalFunctions class is also presented in the foregoing group, it is a static class which provides additional functionality used by consumers.

Single class in the center bottom serves as a DTO class for obtaining information about hotels.

## Transport
[[/images/class_diags/Transport.png|alt="Transport Service Class Diagram"]]

The top group of classes are Entity Framework object-relational mapping classes for database creation and access. Aside from TransportContext, all other classes in that group are used for mapping their structure into database tables.
* TransportContext inherits DbContext - it's used for database connection and access
* Destination - specifies a travel destination and the distance to it from Poland
* Sources - specifies a travel departure city
* Travel - specifies details of a tranport means (flight) which consist of: departure time, destination and source, available seats and price for a person for that travel
* Reservation - specifies how many seats are reserved for a certain reservation for a specific flight
* Booking - specifies a history of booked (purchased) seats for specific travel

Second, bottom-left group of classes are Event Consumers. Transport service includes 7 consumers which handle following events:
* BookTravelEvent
* GetAvailableDestinationsEvent
* GetAvailableSourcesEvent
* GetAvailableTravelsEvent
* ReserveTravelEvent
* UnbookTravelEvent
* UnreserveTravelEvent

Single class on the right is a DTO class for travel details.

## Payments
[[/images/class_diags/Payments.png|alt="Payments Service Class Diagram"]]

Left class is an Event Consumer, it's job is handling ProcessPaymentEvent.

Right class is a DTO class for payment card credentials.
## WebApi
## Frontend????????