VoyageLog – Personal Travel Journal App

Overview

VoyageLog is a native Android application developed using **Java** and **SQLite** that allows users to record and manage their travel experiences in an organized and offline-friendly manner.

The app enables users to add trip details such as title, description, latitude, longitude, and timestamp. Trips are stored locally using SQLite and displayed in a modern card-based interface using RecyclerView. OpenStreetMap (osmdroid) is integrated to visualize trip locations.

Features

*  Add new travel entries
*  View saved trips in a RecyclerView list
*  View trip location using OpenStreetMap
*  Local data storage using SQLite
*  Automatic timestamp recording
*  Modern Material Design UI
*  Fully offline functionality

---

Technologies Used

* Language: Java
* IDE: Android Studio
* Database: SQLite
* UI Components:RecyclerView, Material Design
* Map Integration:OpenStreetMap (osmdroid)
* Build System: Gradle

---

## Project Structure

```
app/
 ├── java/com.example.voyagelog/
 │    ├── MainActivity.java
 │    ├── AddTripActivity.java
 │    ├── TripDetailActivity.java
 │    ├── DBHelper.java
 │    ├── Trip.java
 │    └── TripAdapter.java
 │
 ├── res/
 │    ├── layout/
 │    ├── drawable/
 │    ├── mipmap/
 │    └── values/
 │
 └── AndroidManifest.xml
```

## Application Flow

Add Trip → Save to SQLite → Display in RecyclerView → View Trip Details → Open Map Location

---



## 📦 How to Run the Project

1. Clone the repository:

   ```
   git clone https://github.com/your-username/VoyageLog.git
   ```

2. Open the project in Android Studio

3. Sync Gradle

4. Run on emulator or physical device

---

##  Learning Outcomes

This project demonstrates:

* Android Activity Lifecycle
* SQLite Database (CRUD operations)
* RecyclerView & Adapter Pattern
* Intent-based Navigation
* OpenStreetMap Integration
* Android Project Structure & Gradle Configuration

---

##  Future Improvements

* Edit and delete trip functionality
* Search and filter options
* Cloud backup integration
* User authentication
* Image attachment support
* Dark mode support

---

##  Author

Developed by : Leuva Sahil M
B.Tech / BE – Information Technology

---

