# garbage-reporter
# CleanMap — Live Civic Operations

CleanMap is a real-time civic waste reporting and cleanup coordination platform built for a hackathon Round 1 prototype.

It helps connect **citizens**, **volunteers**, and **cleanup action** through a simple, interactive interface.

## Problem Statement

Garbage dumping is common across urban areas, but reporting and tracking waste spots is often slow and unclear. Citizens may see the problem, volunteers may be willing to help, but there is no fast and simple coordination tool.

CleanMap solves this by allowing users to report waste locations, visualize them on a live map, and let volunteers claim and update cleanup tasks in real time.

## Features

- Report a garbage spot using:
  - browser geolocation
  - map click pin selection
- Upload a photo for each report
- Set severity level:
  - Low
  - Medium
  - High
- View all reports on a real interactive map
- Color-coded severity markers
- Claim cleanup tasks
- Mark tasks as cleaned
- Dashboard with live counts:
  - Total Reports
  - Open Reports
  - In Progress
  - Cleaned
- Urgent hotspots panel
- Live activity feed
- Search and filter reports
- Dark mode toggle
- Live location tracking
- Responsive premium UI

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **UI:** Tailwind CSS (CDN)
- **Map:** Leaflet.js
- **Framework:** React (via CDN)
- **JSX Support:** Babel Standalone

## How It Works

### 1. Report a Spot
Users can create a new report by:
- using browser geolocation, or
- clicking directly on the map to drop a real pin

They can then:
- upload an image
- choose severity
- add a short description
- submit the report

### 2. Map View
All reports are displayed on a live map with color-coded markers:
- **Green** → Low
- **Orange** → Medium
- **Red** → High

### 3. Volunteer Action
Any user can click a report, open the details panel, and claim the cleanup task.
The status updates instantly to **In Progress**.
After cleanup, the report can be marked as **Cleaned**.

### 4. Dashboard and Feed
The app includes:
- a command header with urgent issue count
- dashboard cards for live counts
- urgent hotspot section
- live activity feed
- search and filter tools

## Project Structure

This project is intentionally kept simple for hackathon speed.

- `index.html` → complete single-file application
- `README.md` → project documentation

## Running the Project

### Option 1: Open Directly
You can open `index.html` directly in the browser.

### Option 2: Run on Local Server
For best support, especially for geolocation, run it through a local server.

Example using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Important Note About Geolocation

Browser geolocation and live location tracking work best on:
- `http://localhost`
- `https://`

They may not work correctly when opening the file directly with:

```text
file://
```

## Dummy Data

The prototype includes preloaded dummy reports with realistic coordinates so judges can interact with the app immediately.

## Hackathon Alignment

This project was designed to satisfy the Round 1 requirements:

- report a spot flow
- real map rendering
- real coordinates
- claim cleanup action
- live UI updates without page reload
- dashboard counts
- preloaded dummy reports
- working prototype with usable UI

## Future Improvements

Possible future enhancements:
- backend/database integration
- user authentication
- cloud image storage
- authority dashboard
- push notifications
- report history analytics
- heatmap view
- route optimization for volunteers

## Team Pitch Summary

CleanMap is a lightweight civic operations platform that makes waste reporting faster, cleanup coordination clearer, and urban response more visible in real time.

## Author Note

This version is built as a hackathon prototype with focus on:
- usability
- visual polish
- real interaction flow
- quick deployment
- functional completeness
