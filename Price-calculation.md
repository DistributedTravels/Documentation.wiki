# Price
--- rest of services/info ---
## Transport
Price per single seat and/or person for single flight is calculated based on distance between 2 countries, Source and Destination, one of which always being Poland. The price per person is calculated accordingly:
```
pricePerPerson = distance/2 + random(0-300)
```
We've taken the distance approach since we've noticed that's a pretty close approximate to recently checked seat prices for the most commonly used ferrying companies.

--- rest of services/info ---