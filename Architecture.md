# 🏗️ Architecture

SkyCast follows the MVVM (Model-View-ViewModel) architecture.

---

## View

The SwiftUI view is responsible for displaying the UI and handling user interaction.

Example:
```swift
ContentView.swift
```

---

## ViewModel

The ViewModel handles:

- Business logic
- State management
- Data preparation for the UI

---

## Services

Services are responsible for fetching weather data from the API.

---

## Location Manager

The Location Manager handles:

- Requesting location permission
- Getting the user’s coordinates
- Updating the selected location

---

## Data Flow

1. The user opens the app
2. The app requests location or uses a searched city
3. The ViewModel asks the service for weather data
4. The UI updates automatically