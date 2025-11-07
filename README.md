🗺️ Mapty — Workout Tracker App

Mapty is a simple JavaScript project that allows users to log and visualize their workouts (running or cycling) on an interactive map using the Geolocation API and Leaflet.js. It helps you track your fitness activities by marking locations, viewing distance and duration, and managing workout data directly in the browser.

🚀 Features

📍 Geolocation Integration: Automatically detects your current location using the browser’s Geolocation API.

🗺️ Interactive Map: Built with Leaflet.js, allowing you to add custom workout markers.

🏃 Workout Logging: Record workouts with type, distance, duration, and additional metrics (cadence or elevation).

💾 Local Storage Support: Saves all workouts locally — no database or backend required.

🧭 Dynamic Popups: Displays workout details directly on map markers.

🔄 Responsive & User-Friendly UI: Simple and clean interface with intuitive form input.

🧠 Concepts Used

JavaScript Classes and OOP (Object-Oriented Programming)

ES6 Modules and arrow functions

DOM manipulation and event handling

Geolocation API for fetching user coordinates

Leaflet.js for interactive map rendering

Local Storage API for persisting data

⚙️ How It Works

On loading the page, the app requests permission to access your location.

Once granted, it centers the map on your location.

Click anywhere on the map to log a workout.

Fill in the workout details (type, distance, duration, etc.).

The workout is added both to the sidebar list and as a marker on the map.

Data is saved automatically to local storage for persistence.

🧩 Tech Stack

HTML5

CSS3

JavaScript (ES6)

Leaflet.js (for map rendering)

📸 Screenshot (Optional)

(Add a screenshot here)

![Mapty Screenshot](./screenshot.png)

🏁 Getting Started
1. Clone this repository:
git clone https://github.com/yourusername/mapty.git

2. Open the project folder:
cd mapty

3. Open index.html in your browser.

(No server or npm setup required — it runs purely in the browser!)

⚠️ Requirements

A modern browser that supports:

ES6 JavaScript

Geolocation API

Local Storage

🙌 Credits

Inspired by Jonas Schmedtmann’s JavaScript course project.
Developed by [Your Name] ✨

🧾 License

This project is licensed under the MIT License — feel free to use and modify it.
