# WeatherScope Android project

A polished Android weather app with live forecasts powered by Open-Meteo.

## Included
- Current conditions, feels-like temperature, sunrise/sunset
- Search for a city and use device location
- Interactive hourly forecast and draggable temperature graph
- Changing weather scene for the selected hour
- Humidity, wind, wind direction, rain chance, UV, air quality, pressure, visibility, cloud cover
- Simple explanations for weather measurements
- 7-day forecast

## Build the APK
This ZIP contains the complete Android Studio project and a GitHub Actions workflow, **but not a compiled APK**. A compiled APK could not be produced in this environment because the Android SDK/build tools are not installed.

To build:
1. Upload this folder to a GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build WeatherScope APK** and press **Run workflow**.
4. Download the `WeatherScope-debug-apk` artifact. It contains `app-debug.apk`.

You can also open this folder in Android Studio and build the app with **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Notes
- Internet is required for live weather.
- Location access is optional; city search works without it.
- Weather data and air-quality data are supplied by Open-Meteo.
