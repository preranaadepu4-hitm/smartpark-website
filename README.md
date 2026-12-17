# SmartPark mini-website

A mobile-friendly, dark-themed, single-slot A1 dashboard.

## What works now
- Static responsive website for laptop and phone.
- Dashboard UI for A1 only.
- Polls a public HTTPS status feed every 2 seconds after configuration.

## Important: public live status is not connected yet
The ESP32's `192.168.x.x` address is private to your Wi-Fi network. A public website cannot directly reach it from the internet. The HTTPS cloud receiver and public status-only feed still need to be deployed.

## Configure the public feed later
1. Deploy the secure ESP32 receiver and status-only public feed.
2. Get the public HTTPS URL for the A1 status-only feed.
3. Open `index.html` and set `STATUS_FEED_URL` to that URL.
4. The feed should return either:
   - `{"status":"available","updated_at":"2026-12-17T06:00:00Z"}`
   - `{"status":"occupied","updated_at":"2026-12-17T06:00:00Z"}`
   It may also return `{"occupied":true,"updated_at":"..."}` or false.
5. Upload this folder to a static host such as GitHub Pages or Netlify.

Never put `SMARTPARK_SENSOR_API_KEY` or a Supabase service-role key in this website's JavaScript.

## Local test
Run from this folder:
`py -m http.server 8000`
Then open `http://localhost:8000` on the laptop. To open on a phone on the same Wi-Fi, use `http://YOUR-LAPTOP-IP:8000` and allow the server through Windows Firewall on private networks.

The current version intentionally shows `NOT CONNECTED` until the secure public feed URL is configured. This avoids falsely presenting demo data as live sensor data.
