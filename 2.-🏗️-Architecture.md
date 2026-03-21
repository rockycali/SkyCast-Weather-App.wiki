# 🏗️ Architecture

SkyCast follows the **MVVM architecture**.

---

## 📱 View (SwiftUI)

Handles UI rendering and user interaction.

Example:
- `ContentView.swift`

---

## 🧠 ViewModel

Responsible for:
- Business logic
- State management
- Data transformation

---

## 🌐 Services

Handles API calls and networking.

---

## 📍 Location Manager

- Uses CoreLocation
- Handles permissions
- Provides real-time coordinates

---

## 🔄 Data Flow

1. View triggers action
2. ViewModel processes logic
3. Service fetches data
4. View updates automatically (Combine)

---

## ⚡ Why MVVM?

- Clean separation of concerns
- Scalable
- Easy to test