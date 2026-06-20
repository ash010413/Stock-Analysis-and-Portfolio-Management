# Stock Analysis and Portfolio Management

A full-stack stock research project with web and Android clients. It lets a user search for companies, view quotes and historical charts, read company news, maintain a watchlist, and simulate a portfolio with a virtual cash balance.

I built this while learning how to connect Angular and Android interfaces to an Express API, work with third-party market data, persist user state in MongoDB, and present financial data with charts. It is a course-era project and is no longer actively maintained.

## Project structure

- `WebApp/frontend` — Angular web client
- `WebApp/backend` — Node.js and Express API used by the web client
- `Android/frontend/MyStocks` — Java Android app
- `Android/backend` — copy of the Express API used for the Android version

## Run the web version locally

You need Node.js, npm, a MongoDB database, and API keys from [Finnhub](https://finnhub.io/) and [Polygon.io](https://polygon.io/).

Set these environment variables in your shell. Do not commit their values:

```sh
export FINNHUB_API_KEY="your-finnhub-key"
export POLYGON_API_KEY="your-polygon-key"
export MONGODB_URI="your-mongodb-connection-string"
```

Start the API:

```sh
cd WebApp/backend
npm install
npm start
```

Then start the Angular client in another terminal:

```sh
cd WebApp/frontend
npm install
npm start
```

The client expects the API at `http://localhost:3000`.

## Android version

Open `Android/frontend/MyStocks` in Android Studio. The Android code still references an old hosted backend, which may no longer be available. To run it, replace that base URL with your local or deployed API URL.

Because the dependencies and external APIs have changed since this project was written, some setup or code updates may be needed.
