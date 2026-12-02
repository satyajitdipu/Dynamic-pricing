# Dynamic Pricing API

A small Node.js service that works out a delivery price from the zone, the distance and the type of item being sent. Each organisation can have its own rates per zone and item type.

## How the price is worked out

Every pricing row stores three numbers for an organisation, zone and item type:

- `fix_price`: what you pay for the first `base_distance_in_km` kilometres
- `base_distance_in_km`: how far the fixed price covers
- `km_price`: the rate for every kilometre after that

```
total = fix_price + max(0, total_distance - base_distance_in_km) * km_price
```

For example, with a fixed price of 1000 for the first 5 km and 120 per extra km, a 12 km delivery costs 1000 + 7 × 120 = 1840.

## Stack

- Node.js and Express
- PostgreSQL through Sequelize
- ESLint with the Airbnb config, nodemon for development

## Project layout

```
app.js                       Express app, mounts /api/pricing
config/database.js           Sequelize connection (PostgreSQL)
migrations/index.js          Creates the tables and loads the seed data
src/models/                  Item, Organization, Pricing
src/controllers/PricingControllers.js  Looks up the rate and calculates the total
src/routes/pricingRoutes.js  POST /calculate-price
src/seeders/                 Sample items, organisations and rates
```

## Running it locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start PostgreSQL and update the credentials in `config/database.js` (they default to the local `postgres` user).
3. Create the tables and load the sample data:
   ```bash
   node migrations/index.js
   ```
4. Start the server (port 3000 by default):
   ```bash
   npm run dev
   ```

## API

`POST /api/pricing/calculate-price`

```json
{
  "zone": "central",
  "organization_id": "62377f9e-2b39-4ab5-bf65-8ebe035aa871",
  "total_distance": 12,
  "item_type": "perishable"
}
```

Response:

```json
{ "total_price": 1840 }
```

Item types are `perishable` and `non-perishable`. The API returns 404 if the item type or the rate for that zone and organisation does not exist.

## What I would add next

- Read the database settings from environment variables instead of the config file
- Validate the request body and return 400 for bad input
- Move the calculation into `src/services/priceCalculator.js` (currently an unused helper) and add tests for it
