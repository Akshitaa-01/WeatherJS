# 🌦️ WeatherJS

WeatherJS is a lightweight weather dashboard built with plain HTML, CSS, and JavaScript. Look up a city to see its current weather and a five-entry forecast, or allow location access to load weather for your current coordinates.

## ✨ What it shows

- 🌡️ Current temperature in Celsius, weather description, humidity, and wind speed
- 📅 Weather icons and a five-item forecast with weekday, temperature, and conditions
- 🎨 A background theme that changes for clear, cloudy, rainy, and snowy weather
- ⏳ A loading indicator while weather data is requested

## 🚀 Getting started

There is no build system or package installation. Clone or download this repository, then serve the project directory locally and open the page in a browser.

For example, with Python installed:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>. You can also open `index.html` directly for city search; running a local server is recommended for consistent browser behavior and required for geolocation in many browsers.

## 🧭 Using the app

1. Enter a city name and select the search button, or press Enter.
2. To use your current location, select **Use precise location** and allow the browser's location prompt.

The app requests current conditions first, then loads forecast data for the same city or coordinates. Both requests need an internet connection.

## 🌐 Weather data and dependencies

- Weather information: [OpenWeatherMap Current Weather API](https://openweathermap.org/current) and [5 Day / 3 Hour Forecast API](https://openweathermap.org/forecast5)
- HTTP requests: [Axios](https://axios-http.com/) via jsDelivr CDN
- Search and location icons: [Font Awesome](https://fontawesome.com/) via cdnjs

The API key is currently embedded in `app.js`. Browser-side keys are visible to anyone using the site. Before publishing or sharing a production deployment, use a server-side endpoint and configure an appropriately restricted key. API availability and request limits depend on the OpenWeatherMap account.

## 📁 Project files

```text
WeatherJS/
├── index.html   # Page structure and external script/style includes
├── style.css    # Dashboard layout and visual styles
├── app.js       # Search, geolocation, API requests, and rendering
└── README.md
```

## 📝 Notes

- Geolocation requires user permission and is generally available only on HTTPS pages or `localhost`.
- If a request fails, the app displays a generic alert. Check the city spelling, network connection, API key, and API quota.
- The forecast currently renders the first five forecast records returned by OpenWeatherMap; these are time slots, not guaranteed one-per-day summaries.
