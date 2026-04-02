This project is created by Kailas.T and Prabith.P.Prakash using Googles Antigravity.
                             
SmartBus – Live Transit App
SmartBus is a responsive, web-based mobile application designed to simplify daily transit for commuters in Kerala. It provides real-time bus tracking, digital ticket booking with QR code generation, and personalized user profiles, all wrapped in a sleek, modern UI.
✨ Features
 * Live Route Tracking: Real-time bus simulation on an interactive map using Leaflet.js. Users can track bus progress, view speed, estimated time of arrival (ETA), and see upcoming stops.
 * Digital Ticketing: Seamless booking interface allowing users to select origin/destination (e.g., Palakkad, Thrissur, Shoranur), calculate dynamic fares, and generate a dynamic QR code for ticket validation.
 * Custom Stop Manager: Tap on the map to add personalized, custom bus stops. Saves locally to your device via localStorage.
 * User Profiles & Green Score: Gamified tracking of your carbon footprint ("Green Travel Score"), active passes, and a history of recent trips.
 * SOS Emergency Overlay: A dedicated panic button that simulates notifying emergency services and contacts with your live location.
 * Modern UI/UX: Responsive mobile-first design, fluid CSS animations, animated background orbs, and a dark-mode aesthetic with glassmorphism effects.
🛠️ Technologies Used
 * Frontend: HTML5, CSS3 (Flexbox, Grid, CSS Variables, Animations)
 * Scripting: Vanilla JavaScript (ES6+)
 * Mapping: Leaflet.js v1.9.4
 * Map Tiles: CartoDB Dark Matter
 * Fonts: Google Fonts (Inter, Space Grotesk)
 * Storage: Browser localStorage (for custom stops and trip history)
🚀 Getting Started
This project is entirely self-contained with no build steps or external bundlers required.
 * Download or Clone the repository containing the source code.
 * Ensure you have an active internet connection (required to fetch Leaflet map tiles and Google Fonts).
 * Open index.html in any modern web browser (Chrome, Safari, Firefox, Edge).
Tip: For the best experience, open the developer tools (F12), toggle the device toolbar, and view the app in a mobile viewport (e.g., iPhone 12 Pro or Pixel 5).
📱 App Navigation
The app is divided into four primary screens accessible via the bottom navigation bar:
 * Home: Displays upcoming buses, alerts/notices, and a linear stop tracker for the selected route.
 * Track: Opens the interactive map. Use the "Pause Auto / Resume Auto" button to control the bus simulation. You can also add custom stops by clicking "➕ Add" and tapping anywhere on the map.
 * Ticket: Book a ticket between configured cities. Once paid, a unique QR code is drawn directly onto a <canvas> element. Switch to the "My Tickets" tab to view past purchases.
 * Profile: Manage your transit pass, view your Green Travel Score, toggle preferences (Dark Mode, Voice Announcements), and see your recent trip ledger.
⚙️ Configuration & Data
Currently, the app uses mocked data to demonstrate functionality. You can easily modify the following constants in the <script> tag to adapt the app to your specific routes:
 * STOPS_47B: Array of objects containing stop names, latitudes, and longitudes.
 * FARES: A nested object dictionary managing the cost between different cities.

