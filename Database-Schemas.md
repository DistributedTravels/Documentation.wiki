# Databse Schemas
## Transport Service
Destination and Source tables are static data tables, as of current version not modified by any service action. Destination stores names and distances to travel destinations, while Source stores names of departure cities in Poland.

Travel table is most crucial as it stores all data about available travels (flights), for a specific flight it includes Source & Destination of a travel, departure time, number of free seats and price per seat.

When a reservation is being made, the important details from transport's viewpoint are stored in Reservation table. Details include a reference to which flight it belongs to and number of seats to make temporarily unavailable.

Booking table stores a history of purchases of seats and a new entry is added once a purchase for previous reservation has been made.

[[/images/erd/Transport.png|alt="Transport Service Database Schema"]]

