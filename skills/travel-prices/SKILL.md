---
name: travel-prices
description: Get live Google Flights fares (airlines, times, stops) for a route and date, and Google Hotels prices for a city and dates, plus booking-site prices for a hotel. Use when the user plans a trip, compares fares or hotels, or asks what a flight or stay costs.
---

# Flights and hotels

## Flights for a route and date

```bash
curl "https://automationnation--google-flights-scraper.apify.actor/flights?from=JFK&to=LHR&date=2027-01-20&max=10" -H "Authorization: Bearer $APIFY_TOKEN"
```

`from`/`to`: IATA airport codes; `date`: YYYY-MM-DD. Returns flights with price, airlines, departure and arrival times, duration and stops.

## Hotels in a city for dates

```bash
curl "https://automationnation--google-hotels-scraper.apify.actor/hotels?q=Paris&checkIn=2027-03-12&checkOut=2027-03-14&max=10" -H "Authorization: Bearer $APIFY_TOKEN"
```

Returns hotels with price for your dates, rating, reviews and location. For one hotel's prices on booking sites, pass its `hotelId` from the results:

```bash
curl "https://automationnation--google-hotels-scraper.apify.actor/prices?hotelId=HOTEL_ID&checkIn=2027-03-12&checkOut=2027-03-14&currency=USD" -H "Authorization: Bearer $APIFY_TOKEN"
```

## Tips
- Prices change by the minute; give the time you checked.
- Dates must be in the future.

Cost: flights $0.50 per 1,000; hotels $1 per 1,000. Store: https://apify.com/automationnation/google-flights-scraper · https://apify.com/automationnation/google-hotels-scraper

## Setup (once)

These endpoints run on [Apify](https://apify.com). They need an Apify API token in the environment as `APIFY_TOKEN`:
create a [free account](https://console.apify.com/sign-up) (it includes monthly credit) and copy the token from
[Settings → API & Integrations](https://console.apify.com/settings/integrations). If `APIFY_TOKEN` is not set, ask the user for it;
never print it back. Every request sends `Authorization: Bearer $APIFY_TOKEN`. The first request after a quiet period can take
10–30 seconds while the endpoint wakes up; later ones answer in seconds. Results are billed per item to the token's Apify account.
