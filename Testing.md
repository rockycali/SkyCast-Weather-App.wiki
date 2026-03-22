# 🧪 Testing

This page outlines how **ClimaFlow** was tested to ensure reliability and correct behavior.

---

## ✅ Manual Testing Checklist

- [x] App launches without crashes  
- [x] Location permission prompt appears  
- [x] Weather loads after permission is granted  
- [x] City search works correctly  
- [x] UI updates smoothly  
- [x] No duplicate or incorrect data  

---

## 📍 Location Testing

### Scenario 1: Allow Permission
- Grant location access  
- App automatically loads weather  

### Scenario 2: Deny Permission
- Deny location access  
- App falls back to a default city  

---

## 🌍 Search Testing

- Search for a valid city → weather loads correctly  
- Search for an invalid city → handled gracefully  

---

## 🔄 Data Updates

- Pull-to-refresh reloads current data  
- Weather updates when the selected source changes  
- UI reflects new data instantly  

---

## 🧪 Debug Logs

Representative logs observed during testing:

```swift
📍 requestLocation tapped
📍 requesting permission
📍 authorization changed
📍 didUpdateLocations
🌦 loadWeather called
🌦 cityName updated
🔄 Pull-to-refresh triggered
⚠️ search cancelled
⚠️ load cancelled
```

---

## 📱 Devices Tested

- iPhone Simulator  
- Physical iPhone  

---

## ⚠️ Notes

- Location may update twice on first launch  
- This can happen during permission handling  
- Request cancellation logs may appear when a new request replaces a previous one  
- System-level console warnings (e.g. haptics, keyboard logs) were observed but do not affect app functionality  

---

## 🧠 Future Testing Improvements

- Add unit tests for ViewModel  
- Add UI tests (XCTest / XCUITest)  
- Mock API responses for testing  
- Improve error handling coverage  

---

## ✅ Result

ClimaFlow performs reliably across simulator and physical device testing, including location handling, city search, and data refresh behavior.