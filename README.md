<div align="center">
  <img src="assets/saurgo-banner.svg" alt="Saurgo city mobility" width="100%">
  <h1>Building Saurgo</h1>
  <p><strong>Two apps connecting riders and travellers.</strong></p>
  <p>A map-first city mobility project for Android and the web.</p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Android-Traveller%20%2B%20Rider-3DDC84?logo=android&logoColor=white" alt="Android Traveller and Rider apps">
  <img src="https://img.shields.io/badge/Node.js-24%2B-43853D?logo=node.js&logoColor=white" alt="Node.js 24 or later">
  <img src="https://img.shields.io/badge/Maps-Google%20Maps%20%2B%20OpenStreetMap-4285F4?logo=googlemaps&logoColor=white" alt="Google Maps and OpenStreetMap">
  <img src="https://img.shields.io/badge/Project-In%20development-193c34" alt="Project in development">
</p>

## What I’m building

Saurgo pairs a **Traveller app** for finding and booking a ride with a **Rider app** for publishing routes and managing seats. Both use the same ride service and support mobile-sized screens.

| Traveller | Rider |
| --- | --- |
| Search places or tap the map to set pickup and destination. | Publish one General route with live pickup location and seat count. |
| Discover nearby landmarks with photos and choose General or Comfort. | Match General reservations automatically along the shared route. |
| Compare route-matched vehicles, seat availability and INR fare estimates. | Receive Comfort requests with fare details and a timed response window. |
| Confirm pickup with a rider code or QR, then mark arrival at destination. | Show the route’s pickup code and QR to confirm the traveller. |

## Product features

- **Map-first booking:** current location, place search, tappable map pins, nearby recommendations and route previews.
- **Smart General matching:** show only published routes that follow the same direction and have seats available.
- **Comfort dispatch:** send requests to eligible online riders; the map appears after a rider accepts.
- **Automatic seat timing:** General reservations start a two-minute pickup window; expired bookings free the seat.
- **Pickup confirmation:** rider code and QR, traveller code entry, and trip status updates.
- **Destination completion:** travellers can mark the destination reached; location monitoring can release the seat after they move away.
- **Rider review:** profile and vehicle details, document photo uploads, and reviewer approval before route publishing.
- **Safety tools:** SOS, call 112 in India, location sharing, and opt-in Nearest Connect for nearby rider help.
- **Language and fares:** INR estimates plus English and 13 Indian languages.
- **Android handoff:** tap a map coordinate to open it in the installed Google Maps app, then return to Saurgo.

## Technology

- Node.js ride service with SQLite persistence
- Responsive Traveller and Rider web apps
- Two separately installable Android WebView apps
- Google Maps and Places when configured, with OpenStreetMap and Photon fallback
- Firebase Phone Authentication when configured

Saurgo is in development. Location tracking resumes when returning from Google Maps; Android pauses Saurgo updates while the external map is in front. Google Maps API credentials, SMS delivery and production hosting require separate setup.
