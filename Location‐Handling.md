# 📍 Location Handling

SkyCast uses **CoreLocation** to retrieve the user’s current location and display weather data automatically.

---

## 📌 Overview

The app requests permission, retrieves coordinates, and updates the UI with weather data based on the user’s location.

---

## 🔄 Permission Flow

1. App requests location permission  
2. User grants access  
3. Location coordinates are retrieved  
4. Weather data is loaded automatically  

---

## 📍 Location Manager

SkyCast uses a custom `LocationManager` to:

- Request location access
- Track authorization status
- Fetch current coordinates
- Reverse geocode city name

---

## ⚙️ Authorization States

- `notDetermined` → Request permission  
- `authorizedWhenInUse` → Fetch location  
- `denied` → Use fallback  

---

## 🔁 Automatic Updates

- Location updates trigger weather reload  
- UI updates automatically via ViewModel  

---

## 🚫 Fallback Behavior

If location permission is denied:

- Default city is used  
- User can manually search for a city  

---

## 🧪 Debug Logs

``` id="h0lvmp"
📍 requestLocation tapped
📍 requesting permission
📍 authorization changed
📍 didUpdateLocations
🌦 loadWeather called
🌦 cityName updated
```

---

## ⚠️ Notes

- Location may update twice on first launch  
- This can happen during permission handling  
- Behavior is expected and handled safely  

---

## 🧠 Future Improvements

- Add manual refresh button  
- Improve location accuracy handling  
- Add background updates (optional)  