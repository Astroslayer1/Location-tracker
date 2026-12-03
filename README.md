# Location Tracker

A lightweight, real-time geolocation tracking web application built with **Node.js**, **Express**, **EJS**, and **Socket.io**. It captures live user coordinates via the browser's Geolocation API and broadcasts updates in real time to connected clients on an interactive map.

## Features

- **Real-Time Location Sharing:** Streams live latitude and longitude updates using WebSockets (`Socket.io`).
- **Interactive Map View:** Renders and updates active user markers dynamically on the map.
- **Multi-Client Sync:** Automatically adds markers as users connect and removes them when a user disconnects.
- **Lightweight Architecture:** Minimal Express server paired with server-rendered EJS templates and vanilla JavaScript.

## Tech Stack

- **Backend:** Node.js, Express.js, Socket.io
- **Frontend:** EJS, HTML5, CSS3, Vanilla JavaScript, Leaflet.js

## Project Structure

```text
Location-tracker/
├── public/
│   ├── css/
│   │   └── style.css      # Map and layout styling
│   └── js/
│       └── main.js        # Geolocation tracking, Socket.io client & map rendering
├── views/
│   └── index.ejs          # Main map interface template
├── app.js                 # Express server and Socket.io event handlers
├── package.json           # Project metadata and dependencies
└── .gitignore