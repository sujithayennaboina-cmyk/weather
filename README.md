# WeatherNow — Project 04

A responsive live weather dashboard built with HTML, CSS, and vanilla JavaScript. It uses the free Open-Meteo Geocoding and Forecast APIs; no API key is required.

## Features

- Search for a city and look up its coordinates with the Open-Meteo Geocoding API.
- Fetch current temperature, apparent temperature, humidity, wind speed, and weather code.
- Display a five-day forecast with daily maximum/minimum temperatures.
- Map WMO weather codes to readable text labels and visual icons.
- Use `fetch()` with `async`/`await` and check `response.ok` before parsing JSON.
- Validate empty input and show loading, success, city-not-found, and network/API error states.
- Disable the search controls while a request is in progress.
- Save the last successfully searched city in `localStorage`.
- Debounce client-side input validation; no API request is sent on every key press.
- Build forecast cards with DOM methods and `textContent`.
- Responsive layout for desktop and mobile.

## Run the project

1. Extract `WeatherNow_Project04.zip`.
2. Open the project folder in VS Code.
3. Open `index.html` with the VS Code Live Server extension (recommended), or use any local static web server.
4. Search for a city such as Hyderabad, Pune, London, or Tokyo.

An internet connection is required because weather data is fetched from Open-Meteo.

## API endpoints

- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast: `https://api.open-meteo.com/v1/forecast`
- Documentation: https://open-meteo.com/en/docs

## Error handling note for submission

The application checks the HTTP response status before reading JSON. If the city search returns no results, it displays a “City not found” message. Empty input is validated before any request is made. Network failures and unsuccessful API responses display friendly messages. The search button is disabled while requests are running and is re-enabled in a `finally` block, including when an error occurs.

## Submission checklist

- [ ] Test a valid city and confirm current conditions plus all five forecast days appear.
- [ ] Test an unknown city and confirm the “City not found” message.
- [ ] Submit an empty input and confirm validation appears.
- [ ] Test with the network disconnected and confirm a network error appears.
- [ ] Refresh after a successful search and confirm the last city is restored.
- [ ] Test the layout at a mobile screen width.
- [ ] Publish the folder with GitHub Pages and submit the live app URL.
- [ ] Submit the source-code repository URL and the error-handling note above.

## Project structure

```text
WeatherNow_Project04/
├── index.html
└── README.md
```
