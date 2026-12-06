# KrushiNet

Marketplace where farmers list produce and buyers browse, review and save listings, with a price-analysis module for agricultural commodities across Indian states.

## Features

- Listings CRUD with image upload to Cloudinary (multer)
- Reviews, favourites, and search by name or category
- JWT authentication, passwords hashed with bcrypt
- Price analysis per commodity and state:
  - trend, volatility, min / max / mean over a rolling window
  - anomalies: prices with |z-score| > 1.7
  - next-day estimate: 3-point moving average adjusted by the recent trend
- Chat assistant on Gemini (`gemini-2.0-flash`)
- City geocoding through the OpenWeatherMap API

## Data

The price history is synthetic. `market-data-generator.py` generates it with seasonal and per-state price factors, and `src/utils/populate.js` loads it into MongoDB. It is not real mandi data.

The bundled dataset ends in December 2024 and the analysis looks at the last 120 days, so regenerate it with current dates before expecting results.

## Stack

Node.js, Express, EJS, MongoDB (Mongoose), Cloudinary, Gemini API

## Run

Requires Node 18–24. `jsonwebtoken` depends on `buffer-equal-constant-time`, which crashes on Node 25+ (`SlowBuffer` was removed).

```sh
cp .env.example .env   # fill in MongoDB, JWT, Gemini, OpenWeatherMap and Cloudinary values
npm install
node src/utils/populate.js   # optional: load the sample price data
npm start                    # http://localhost:3000
```

## Layout

```
app.js                  entry point
src/api/routes          HTTP routes
src/api/controllers     request handlers
src/api/services        market analysis, chatbot
src/api/models          Mongoose schemas
src/views               EJS templates
market-data-generator.py
```
