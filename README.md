# Flutter Weather App 🌤

This is a simple weather app built using Flutter. It fetches current weather data from the OpenWeatherMap API based on a user-input city.

---

## 📦 Features

- Enter any city name and get:
  - Temperature (°C)
  - Weather description (e.g., "clear sky")
- Real-time data from OpenWeatherMap
- Error handling and loading indicators

---

## 📁 Project Structure

```
lib/
├── main.dart              # Main UI and app logic
├── weather_model.dart     # Weather data model
├── weather_service.dart   # API service to fetch weather
```

---

## 🚀 How to Run

1. **Clone or download this project**
2. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
3. Open `lib/weather_service.dart` and replace:
   ```dart
   static const String apiKey = 'YOUR_API_KEY';
   ```
4. In your terminal, run:

```bash
flutter pub get
flutter run
```

---

## 📸 Output Preview

- Enter city name like `Kathmandu`, `Delhi`, or `New York`
- Tap "Get Weather"
- Weather details will display below the button

---

## 🧑‍💻 Developer Info

**Name**: _[Rajnish roy]_