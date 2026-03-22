# 🏗️ Architecture

ClimaFlow follows the **MVVM (Model-View-ViewModel)** architecture, ensuring a clean separation of concerns and scalable code structure.

---

## 🧩 Overview

The app is divided into distinct layers:

- **View (SwiftUI)** → UI rendering  
- **ViewModel** → State & business logic  
- **Model** → Structured data  
- **Services** → API communication  
- **Location Manager** → Location handling  

---

## 🖥 View (SwiftUI)

The SwiftUI views are responsible for:

- Rendering the user interface  
- Handling user interactions  
- Reacting to state changes  

Example:
```swift
ContentView.swift