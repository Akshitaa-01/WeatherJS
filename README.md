# 🌦️ WeatherJS

WeatherJS is a lightweight weather dashboard built with HTML, CSS, and JavaScript. Search for a city to see current conditions and a short forecast, or allow location access to check the weather around you.

## 🌍 Live demo

Try WeatherJS here: [https://akshitaa-01.github.io/WeatherJS/](https://akshitaa-01.github.io/WeatherJS/)

> The live site is deployed using GitHub Pages.

## ✨ Features

- 🌡️ Current temperature in Celsius, weather conditions, humidity, and wind speed
- 📅 Weather icons and a five-entry forecast
- 🎨 Background themes that respond to clear, cloudy, rainy, or snowy weather
- 📍 City search or browser-based location lookup
- ⏳ Loading indicator while weather data is fetched

## 🚀 Run locally

There is no build step or package installation. Clone or download the repository and open `index.html` in a browser. City search works directly from the page. To use geolocation, open it from a secure context such as a deployed HTTPS site or `localhost`, then allow the browser's location prompt. Both features need an internet connection.


## 🧭 Using the app

1. Enter a city name and select the search button, or press Enter.
2. To use your current location, select **Use precise location** and allow the browser's location prompt.

WeatherJS requests current conditions and then loads forecast data for the same city or coordinates.

## 📚 What I learned

- Integrating third-party REST APIs using Axios.
- Working with asynchronous JavaScript using `async/await` and error handling.
- Using the Browser Geolocation API to retrieve latitude and longitude.
- Manipulating the DOM to dynamically render API responses.
- Handling loading states and API failures.
- Updating UI styling dynamically based on weather conditions.

## 🔌 APIs and libraries

- Weather data: [OpenWeatherMap Current Weather API](https://openweathermap.org/current) and [5 Day / 3 Hour Forecast API](https://openweathermap.org/forecast5)
- HTTP requests: [Axios](https://axios-http.com/) loaded from jsDelivr
- Icons: [Font Awesome](https://fontawesome.com/) loaded from cdnjs

### API key

WeatherJS uses an OpenWeatherMap API key to retrieve weather data. To run your own instance, create an [OpenWeatherMap account](https://home.openweathermap.org/users/sign_up), get an API key, and replace the placeholder value of `apiKey` in `app.js` with your key.

**Note:** The API key used in this frontend application is publicly accessible. Usage is subject to the API provider's limits. For production applications, API keys should be stored server-side and requests should be routed through a backend.

## 📁 Project files

```text
WeatherJS/
├── index.html   # Page structure and external script/style includes
├── style.css    # Dashboard layout and visual styles
├── app.js       # Search, geolocation, API requests, and rendering
└── README.md
```

## 📝 Notes

- If a request fails, check the city name, internet connection, and API key.
- The forecast displays the first five 3-hour forecast records returned by OpenWeatherMap, not five daily forecasts.
