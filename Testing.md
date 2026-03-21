# 🧪 Testing

This page outlines how SkyCast was tested to ensure reliability and correct behavior.

---

## ✅ Manual Testing Checklist

- [ ] App launches without crashes  
- [ ] Location permission prompt appears  
- [ ] Weather loads after permission is granted  
- [ ] City search works correctly  
- [ ] UI updates smoothly  
- [ ] No duplicate or incorrect data  

---

## 📍 Location Testing

### Scenario 1: Allow Permission
- Grant location access  
- App should automatically load weather  

### Scenario 2: Deny Permission
- Deny location access  
- App should fall back to default city  

---

## 🌍 Search Testing

- Search for a valid city → weather loads  
- Search for an invalid city → handled gracefully  

---

## 🔄 Data Updates

- Weather updates when location changes  
- UI reflects new data instantly  

---

## 🧪 Debug Logs

```
📍 requestLocation tapped
📍 authorization changed
📍 didUpdateLocations
🌦 loadWeather called
🌦 cityName updated
```

---

## 📱 Devices Tested

- iPhone Simulator  
- Physical iPhone  

---

## ⚠️ Known Issues During Testing

- Location may update twice on first launch  
- Minor delay in city name update  

---

## 🧠 Future Testing Improvements

- Add unit tests for ViewModel  
- Add UI tests (XCTest / XCUITest)  
- Mock API responses for testing  
- Improve error handling coverage  

---

## ✅ Result

SkyCast performs reliably under normal usage conditions and handles edge cases appropriately.